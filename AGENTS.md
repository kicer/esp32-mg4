# AGENTS.md

给接手这个项目的人（或 AI）看的说明。目标是：读完能独立改数据、编译、烧录、排查。

---

## 一、这个项目是什么

一块 ESP32-S3 当 Wi-Fi 热点。MG4 车机连上后，应用商店的所有请求由 ESP32 本地应答，
从而把指定的 APK 装进车机。**全程不需要互联网**，ESP32 也不替车机转发任何流量。

当前上架的应用只有一个：**悬浮仪表盘**（`ov.dash`）。

## 二、架构

```
车机 ──Wi-Fi──> ESP32 (192.168.2.1)
                  │
                  ├─ UDP 53   劫持 4 个商店域名 → 本机，其余 NXDOMAIN
                  ├─ TCP 80   任何请求回 204（车机联网探测）
                  └─ TCP 443  读 ClientHello 取 SNI
                                ├─ 命中商店域名 → 本地应答
                                └─ 未命中 → 立即关闭（不做 TLS 握手）
```

四个业务接口全部本地应答，数据来自 `main/assets/` 里嵌入的 JSON：

```
POST /eco/ippf/appMarket/vehicle/banner/list
POST /eco/ippf/appMarket/vehicle/category/recommend/list
POST /eco/ippf/appMarket/vehicle/category/ordinary/list
POST /eco/ippf/appMarket/vehicle/app/detail       ← appId/vin 从请求体动态回填
GET  /ecology/*.apk                               ← 本地 APK，支持 Range/206
GET  /ecology/*.png                               ← 1×1 占位图
```

## 三、目录与职责

```
main/
├── main.c         SoftAP 起在 192.168.2.1，按序启动各服务，调用 rules_init()
├── dns_server.c   UDP 53，劫持表见 rules.c 的 k_hosts 与 dns_server.c 的 HIJACK
├── http80.c       TCP 80，读取后一律回 204
├── tls443.c       TCP 443：peek SNI → 分流 → TLS 握手 → 解析 HTTP → 应答
├── rules.c        域名匹配、路径匹配、资源 blob、detail 模板替换
├── rules.h        枚举 RULE_*、blob_t、对外接口
└── assets/        全部运行时数据，编译时嵌入固件
    ├── banner.json / recommend.json / ordinary.json   列表响应
    ├── detail.json                                    详情响应模板
    ├── ovdash.apk                                     下发的 APK
    ├── placeholder.png                                1×1 占位图
    └── chain.pem / leaf.key.pem                        证书链与私钥
```

**资源与代码的耦合**：`main/CMakeLists.txt` 里的 `EMBED_FILES` / `EMBED_TXTFILES` 决定哪些文件进固件，
`rules.c` 里用 `_binary_<下划线化的文件名>_start/_end` 引用它们。**改文件名必须同时改这两处**，
否则符号找不到。

## 四、改数据（最常见的操作）

### 更新 APK

1. 拿到新 APK，用 aapt 读出真实版本号，**不要手抄**：

   ```bash
   aapt dump badging new.apk | grep '^package'
   ```

2. 覆盖 `main/assets/ovdash.apk`

3. 同步三个 JSON 里的四个字段（都要跟着改）：

   ```json
   "appVersionCode": "<versionCode>",
   "appVersionName": "<versionName>",
   "appActualSize":  "<APK 字节数 / 1024，取整>",
   "appDisplaySize": "<同上>K"
   ```

   - `detail.json`：在 `data` 对象里
   - `recommend.json`：在 `data.appList[]` 对应元素里
   - `ordinary.json`：在 `data.appCategoryList[0].appList[]` 对应元素里

   **注意层级**：这些字段属于「应用条目」，不属于 `data` 顶层，也不属于根对象。
   放错层级不会报错，但固件里会同时出现新旧两个版本号。

4. 编译 → 烧录 → 车机上确认版本号正确

### 换证书

替换 `chain.pem`（含叶子+中间链）与 `leaf.key.pem`（RSA 私钥），重新编译。
自签证书车机不认，只能用原厂链签发的。

### 新增第二个应用

需要在四处同时加：`rules.h` 枚举、`rules.c` 的资源与匹配分支、`tls443.c` 的 `switch`、
以及列表 JSON 里一条新的 AppItem（带自己的 `appId` 和 `appResourceUri`）。
V0.13 之前做过双应用版本，可参考 git 历史。

## 五、编译与发布

**远程仓库**：

```
origin   git.foresh.com（日常推送，钩子同步到 GitHub）
github   github.com（CI 宿主，钩子失效时应急直推）
```

CI 跑在 GitHub Actions 上，靠 Gitea 的钩子把提交和 tag 同步过去。钩子挂了的话
CI 不会触发、也不会报错，这时手动 `git push github <ref>` 绕过。

**只认 tag**。普通 push 不触发编译，避免浪费 CI。

```bash
git tag -a v0.18 -m "说明"
git push origin v0.18     # origin = Gitea，钩子自动同步到 GitHub 触发 CI

# 应急：钩子失效时直接推 GitHub
git push github v0.18
```

CI（GitHub Actions）做的事：

```
checkout → touch main/assets/* → idf.py build → 收集 bin → 合并单文件镜像 → 算 sha256 → 建 release
```

产物：`esp32-mg4-full.bin`（单文件，烧到 0x0 即可）+ 三个分体 bin + `SHA256SUMS`。

本地编译（需要 ESP-IDF v5.2）：

```bash
idf.py set-target esp32s3
idf.py build
python3 tools/merge_bins.py build
```

### 发布到 Gitea

GitHub 出的 release 国内访问常需代理，所以同一份产物也在自建 Gitea 上发一份。

```bash
# 1) 先把 GitHub release 里的产物抓到本地 dist/
cd dist
BASE=https://github.com/kicer/esp32-mg4/releases/download/v0.15
for f in esp32-mg4-full.bin bootloader.bin partition-table.bin esp32-mg4.bin SHA256SUMS; do
    curl -sL --proxy socks5h://127.0.0.1:8888 -o "$f" "$BASE/$f"
done
shasum -a 256 -c SHA256SUMS    # 必须全 OK

# 2) 发布（同 tag 的 release 已存在会复用，已有附件会跳过）
cd ..
GITEA_PASS='<密码>' bash tools/release-gitea.sh v0.15
```

脚本做的事：

- 走 Gitea 的 release 接口：`POST /repos/{owner}/{repo}/releases/{id}/assets`
- 先查同 tag 的 release，没有就创建
- 上传 `dist/` 下所有 `*.bin` 与 `SHA256SUMS`
- **Gitea 不检查附件重名**，重复上传会得到两份，所以脚本会先列出已有附件再跳过

发布后的对外地址：

```
发布页  https://git.foresh.com/kicer/esp32-mg4/releases/tag/<tag>
镜像    https://git.foresh.com/kicer/esp32-mg4/releases/download/<tag>/esp32-mg4-full.bin
```

**README 里的下载链接要跟着版本改**，这是最容易忘的一步。同时固件体积描述（「约 1.xMB」）也要跟着改。

### 写 release 描述

GitHub 那边的 release 是 CI 自动建的，body 里只有 commit 号。Gitea 这边手动发，
建议把本版改了什么写清楚，否则过几个月回看只能翻 commit。

用 API 补写：

```bash
curl -u 'user:pass' -X PATCH \
  -H 'Content-Type: application/json' \
  -d '{"body":"本版改动：..."}' \
  https://git.foresh.com/api/v1/repos/kicer/esp32-mg4/releases/<release_id>
```

### 固件体积参考

| 内容 | 体积 |
|---|---|
| 只有悬浮仪表盘（当前） | ≈ 1.06 MB |
| 加德赛无线ADB 时的版本 | ≈ 1.58 MB |
| 每个额外 APK 的增量 | ≈ 该 APK 的原始字节数（APK 本身已是 zip，再压缩几乎无收益） |

体积变化是判断「资源有没有真编进去」的最快信号：改完 APK 但镜像大小纹丝不动，
基本就是 EMBED 没生效或者被 gc-sections 丢了。

## 六、烧录

```bash
esptool -c esp32s3 -p /dev/cu.usbmodem* -b 460800 \
  write-flash --flash-mode dio --flash-freq 80m --flash-size 8MB \
  0x0 esp32-mg4-full.bin
```

烧前务必确认镜像内容正确：

```bash
strings esp32-mg4-full.bin | grep -o '"appVersionName":"[^"]*"' | sort -u
```

**必须只有当前版本**。多出旧版本号说明 JSON 里有残留字段。

## 七、调试

**串口**（USB-Serial/JTAG，不需要额外转接板）：

```bash
bash tools/serial-log.sh 30        # 读 30 秒
bash tools/serial-watch.sh         # 后台常驻，写 logs/esp32-serial.log
```

**打开串口时不要拉 DTR/RTS**——板子上的 DTR 接了 EN，拉低会把芯片按在复位状态，
表现就是「怎么都没有日志」。`tools/serial_watch.py` 已经处理了这点。

**商店侧日志**（车机 adb 可达时）：

```bash
adb logcat -d | grep -iE "PackageInstaller|INSTALL_FAILED|okdownload|appstore"
```

能直接看到下载进度、安装失败原因。

## 八、踩过的坑（都踩实了）

### 1. EMBED 数据不更新

改了 `main/assets/*.json`，CI 编译出来的镜像还是旧内容。
原因：ESP-IDF 的 `EMBED_*` 按 mtime 判断是否重新生成，`git checkout` 出来的文件 mtime 统一，
被判为「未改动」。

**已在 workflow 里加 `touch main/assets/*`**，新增资源或改名时记得这块没有遗漏。

### 2. 资源被链接器丢弃

`EMBED_FILES` 里写了文件，但代码里没引用对应符号 → `--gc-sections` 把它当死代码丢掉，
固件体积不变，运行时下发 0 字节。

**特征**：商店下载进度一直是 0，随后报 `FileNotFoundException`。
`rules_init()` 里的启动日志会打印各资源长度，为 0 就是没接上。

### 3. 共享 TLS 上下文被并发污染

早期版本所有连接共用一份 `mbedtls_ssl_config` + `mbedtls_pk_context`，
并发握手时 RSA 上下文互相覆盖，`mbedtls_pk_sign()` 自检失败，报 `-0x4380`。

**现在每个连接独立创建 config + pk_context**，证书链 `s_crt` 只读可共享，
drbg 用互斥锁 `locked_rng` 保护。改这块时别退回去。

### 4. 内部 RAM 不够

512KB 内部 RAM 被 Wi-Fi + 6 个 TLS 任务栈 + TLS 上下文吃光，
RSA 大数运算 `BIGNUM - Memory allocation failed`。

**现在 `CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y`，mbedTLS 堆走 8MB PSRAM**。

### 5. IPv6 绕过

车机拿到 IPv6 默认路由后会绕过 pf/rdr。ESP32 这边靠 **DHCP 只下发 IPv4、不发 RA** 规避，
`CONFIG_LWIP_IPV6` 保持关闭。不要打开。

### 6. 后台应用重试风暴

无上行时百度地图的 DoH 会以 20 连接/秒 重试。不加限制会把任务栈打光。

**`tls443.c` 有并发闸 `TLS_MAX_CONN = 6`**，超出直接关连接。

### 7. 80 端口必须回 204

车机的联网探测是 `http://204.z-onesoft.com/`（80 端口）。
80 不可用 → 探测失败 → `VALIDATED` 撤销 → 流量整体切 4G → 商店零请求。

## 九、约束

| 项 | 要求 |
|---|---|
| Flash | ≥ 8MB（配置按 8MB，实测板子是 16MB） |
| PSRAM | 8MB Octal，必需 |
| 芯片 | ESP32-S3（mbedTLS 需要硬件加速支持） |
| 证书 | 仅对未更新信任库的车机有效 |
| 适用范围 | 仅本人车辆，仅供技术研究 |

## 十、上游与参考

- 规则模型来自 [MG4-Playground/MG4-APK-Injector](https://github.com/MG4-Playground/MG4-APK-Injector)
  （Windows 版，Python 代理 + 移动热点）。`store_rules.json` 的 serve/patch 结构、
  多 SAN 证书不按 SNI 切换 context、detail 的 appId 动态回填，都是沿用它的设计。
- 本固件把形态换成了「ESP32 自身作为 AP」，省掉宿主机的 hosts 劫持与 U 形转发。

## 十一、ESP32-C3 支持（本分支，未验证）

⚠️ **本分支的 C3 支持没有完成硬件验证**，不要合并回 main，除非你手上有能正常发射的 C3 板子。

### 实测硬件

```
ESP32-C3 (QFN32) rev v0.4
Features: Wi-Fi, BT5, Single Core, 160MHz, Embedded Flash 4MB (XMC)
PSRAM: 无
MAC: 8c:45:98:d9:9f:60
```

### 配置差异

| 项 | S3（main） | C3（本分支） |
|---|---|---|
| `sdkconfig` | `sdkconfig.defaults` / `sdkconfig.4mb` | **`sdkconfig.c3`** |
| Flash 模式 | QIO | **DIO**（见坑 1） |
| PSRAM | 8MB Octal / 2MB Quad | **无**，相关配置全删 |
| SSL IN 缓冲 | 8192 | **2048** |
| LWIP socket | 16 | **8** |
| TLS 并发 | 6 | **2**（`tls443.c` 里条件编译） |
| CPU | 240MHz | **160MHz** |

### 踩过的两个坑

**坑 1：Flash 模式必须 DIO**

`sdkconfig.c3` 从 `sdkconfig.defaults` 复制时把 `CONFIG_ESPTOOLPY_FLASHMODE_QIO` 一起带了过来。
C3 这颗 XMC flash 不认 QIO 时序，bootloader 读指令拿到垃圾数据，
表现是启动即 `Guru Meditation Error: Load access fault`，`MTVAL` 是个未映射地址（如 `0x60ffe01c`）。
改成 `CONFIG_ESPTOOLPY_FLASHMODE_DIO=y` 后 bootloader 正常。

注意 **esptool 烧录时的 `--flash-mode dio` 改不了这个** —— 那只影响写入过程，
bootloader 内部读 flash 用的是编译进去的配置。

**坑 2：IDF v5.2 跑不了 rev v0.4**

同一个镜像：
- CI 用 `espressif/idf:v5.2` 编出来的 → 启动后 panic（同一个 unmapped address）
- 本地用 `esp-idf-v5.5.2` 编出来的 → 正常启动到 `AP 已启动`

v5.2 发布时 C3 rev v0.4 还没定型，底层 ROM 调用约定变了。**C3 变体必须用 v5.5.2 或更高。**

### 未验证的部分

**射频发射**。这块测试板的表现：

```
接收   正常，扫描到 SHBootDry 的 RSSI -26 dBm
发射   异常
       · softAP 起了、beacon 配了、TX power 拉满 20dBm，手机和 Mac 都扫不到
       · STA 模式连 SHBootDry：auth 有时过、有时不过，assoc 后 4-way 握手超时
```

已排除：配置、信道（1 和 6 都试过）、RF 校准（重新校准过）、发射功率（`esp_wifi_set_max_tx_power(80)` 返回 ok、`get` 读回 80）。
PCB 贴片天线的匹配网络或发射通路大概率有硬件故障。

### 拿到好板子后怎么验证

1. 烧 `esp32-mg4-full-c3.bin`（或本地 `idf.py -B build-c3 -DSDKCONFIG_DEFAULTS="sdkconfig.c3" build`）
2. 串口看到 `AP 已启动` 后，用手机扫 `MG4-AP`
3. 扫得到 → 再验证车机装机，重点看 TLS 握手耗时（单核 160MHz 无硬件加速，预计 1-3 秒）
4. 全通过再 `git checkout main && git merge feat/c3-support`

### 本地编译 C3（需要 IDF v5.5.2）

```bash
export IDF_TOOLS_PATH=/Users/kicer/workspace/esp32/espressif     # 按实际路径
. /Users/kicer/workspace/esp32/esp-idf-v5.5.2/export.sh
idf.py -B build-c3 -DSDKCONFIG_DEFAULTS="sdkconfig.c3" set-target esp32c3
idf.py -B build-c3 build
```

注意 `-B build-c3` 用独立构建目录，别污染 S3 的 `build/`。

---
