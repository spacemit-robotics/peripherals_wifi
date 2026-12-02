## 项目简介
本组件提供基于 NetworkManager (nmcli) 的 WiFi 管理接口实现，封装了扫描、连接、断开、热点(AP)等常见功能，便于在 Linux 设备上统一使用 `wifi.h` 的 API。

## 功能特性
支持：
- STA 模式扫描、连接、断开、获取当前连接信息
- 列出已保存网络、删除保存网络
- 自动重连开关、按 SSID 自动连接
- AP 启动/关闭、获取 AP 配置缓存
- 获取/设置 MAC（设置后自动重连以生效）
- 可选注册消息回调（事件通知）
- 查询连接和扫描结果的 RSSI（以 dBm 返回）

不支持或有限支持：
- 依赖 NetworkManager/nmcli，非 NetworkManager 环境不可用
- Linkd 相关协议接口未实现（返回不支持）
- AP 配置获取仅返回本组件内部缓存（非实时查询）

## 快速开始
### 环境准备
- Linux 系统已安装并运行 NetworkManager
- `nmcli` 命令可用
- 查询 RSSI 需要安装 `iw`；Bianbu/Debian/Ubuntu 可使用 `sudo apt install iw`

RSSI 说明：`wifi_sta_info.rssi` 和 `wifi_scan_result.rssi` 返回负数 dBm，例如 `-53`；这取代此前 `nmcli` 提供的 0–100 信号百分比，调用方需要按 dBm 解读。返回 `0` 表示没有取得有效读数，不代表 `0 dBm`；未安装 `iw`、命令失败或找不到匹配的 BSSID 时，RSSI 为 `0`，但其他连接/扫描数据仍可用。连接 RSSI 从 `iw dev <网卡名> link` 读取；扫描 RSSI 从 `iw dev <网卡名> scan dump` 的已有缓存中按 BSSID 匹配，不会由该查询主动触发扫描。

### 构建编译
仅使用本目录进行独立编译（脱离 SDK）：
```bash
mkdir -p build
cd build
cmake .. -DBUILD_TESTS=ON
make -j4
```

### 运行示例
```bash
./test_wifi_demo scan
./test_wifi_demo connect <ssid> [password]
./test_wifi_demo info
./test_wifi_demo disconnect
./test_wifi_demo list
./test_wifi_demo setmac wlan0 a8:a0:92:1f:c7:39
```
如需事件回调：
```bash
./test_wifi_demo cb scan
```

### 消息回调说明
- 在 `wifi_init()` 成功后注册消息回调。回调在 API 调用期间同步执行，注册参数通过 `msg->private_data` 传入；传入 `NULL` 回调可注销，`wifi_deinit()` 也会清除注册。该库不是线程安全的，所有 WiFi API（包括注册、注销和 `wifi_deinit()`）必须由调用方串行调用；库内部不加锁，也不检测并发调用。
- `cb` 示例选项会在初始化后调用 `wifi_register_msg_cb()`，例如 `./test_wifi_demo cb on station` 会打印 `[cb] dev_status=1`。只保留一个注册回调；在回调外按串行约定重新注册会替换原回调及其参数。注册/替换/注销成功返回后，之后触发的通知使用新的注册；回调执行期间尝试注册、替换、注销或调用 `wifi_deinit()` 会返回 `WIFI_STATUS_BUSY`。
- 回调消息 `msg` 仅在本次回调期间有效，需要延后使用时复制消息内容。`private_data` 指向调用方对象；对象必须保持有效，直到使用它的回调全部返回。回调是同步执行的，且所有 WiFi API 必须串行调用，因此在回调外成功替换或注销后，库内旧回调已返回。这个保证只覆盖 WiFi 库的同步调用，不覆盖回调自行启动或排队的异步任务；若这些任务保留 `arg` 或其指向的数据，调用方必须等相关任务结束后再释放对象。替换/注销不会等待或取消应用任务。不要在回调内部注销/替换回调、调用 `wifi_deinit()` 或执行会改变 WiFi 状态的 API，也不要提前释放其参数。回调应尽快返回。
- 目前仅以下操作会同步发送通知，且只在操作成功后发送：`wifi_on()` / `wifi_off()`、`wifi_sta_connect()` / `wifi_sta_disconnect()`、`wifi_ap_enable()` / `wifi_ap_disable()`。其他 API 不发送消息回调；本接口也不订阅 NetworkManager 后台事件，因此其他程序造成的断网、漫游不会自动触发回调。`wifi_sta_disconnect()` 的通知表示断开请求已接受，不保证底层断开过程已完成。

## 详细使用
保留，引用到后续的官方文档。

## 常见问题
- 扫描结果为 0：确认 `nmcli device wifi list` 是否有输出，NetworkManager 是否运行。
- RSSI 为 0：确认 `iw` 已安装，再检查 `iw dev <网卡名> link` 或 `iw dev <网卡名> scan dump` 是否输出有效 dBm；扫描结果还依赖缓存中存在匹配 BSSID 的记录。
- `wifi_init` 失败：检查 `nmcli -t -f RUNNING general` 返回值。
- 设置 MAC 后未生效：需要自动重连，且硬件/驱动需支持克隆 MAC。

## 版本与发布
版本以本目录 `package.xml` 中的 `<version>` 为准。

| 版本   | 日期       | 说明 |
| ------ | ---------- | ---- |
| 0.1.0  | 2026-02-28 | 初始版本，支持wifi连接，开启ap等 |

## 贡献方式
欢迎参与贡献：提交 Issue 反馈问题，或通过 Pull Request 提交代码。

- **编码规范**：本组件 C 代码遵循 [Google C++ 风格指南](https://google.github.io/styleguide/cppguide.html)（C 相关部分），请按该规范编写与修改代码。
- **提交前检查**：请在提交前运行本仓库的 lint 脚本，确保通过风格检查：
  ```bash
  # 在仓库根目录执行（检查全仓库）
  bash scripts/lint/lint_cpp.sh

  # 仅检查本组件
  bash scripts/lint/lint_cpp.sh components/peripherals/wifi
  ```
  脚本路径：`scripts/lint/lint_cpp.sh`。若未安装 `cpplint`，可先执行：`pip install cpplint` 或 `pipx install cpplint`。
- **提交说明**：提交 Issue 或 PR 前请描述硬件型号、GPIO 编号与复现步骤。


## License
本组件源码文件头声明为 Apache-2.0，最终以本目录 `LICENSE` 文件为准。
