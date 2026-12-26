# ZWRT U-Boot 一键刷机工具 · ZTE/CMCC G1715V5 专版（Windows x64）

> 基于上游 [`1948067484/zwrt-uboot-oneclick`](https://github.com/1948067484/zwrt-uboot-oneclick) 构建，**仅保留 ZTE/CMCC G1715V5（ZX279133）单型号**，上游其余机型与安装器已全部移除。配套引导层仓库 [`JK-Lau/g1715v5-uboot-build`](https://github.com/JK-Lau/g1715v5-uboot-build)。

## G1715V5 适配内容

- 内嵌 `zwrt-uboot-install-g1715v5`（925,600 B，SHA256 `4b4db03fe62aae52cac24ca56c66867bc7df9e49460615d35d35f4a04fd2f60f`），对应 [`g1715v5-uboot-build` v2026.12.27](https://github.com/JK-Lau/g1715v5-uboot-build/releases/tag/v2026.12.27)（上游 `ba32ab61`），并写入 `assets/SHA256SUMS`。
- `assets/boards.json` 仅含 `g1715v5`：`model = ZTE/CMCC G1715V5 (ZX279133 FTTR)`、`compatibles = zte,g1715v5 / zte,zxhn-g1715v5`、`mtd1_size = 3145728`（3 MiB）、`stock_env_size = 131072`；原厂 DT model `ZTE 133` 在完整 G1715V5 分区布局下可自动识别。
- GUI 默认 IP `192.168.10.1`、Telnet 用户名 `root`（密码已预填）；「仅测试上传」默认机型为 `g1715v5`；「远程获取最新安装器」指向本仓库最新 Release。
- 内置 `mtd-rw.ko`（`vermagic=7.3.10`，与 G1715V5 ZWRT 内核一致），仅在 `--check` 报告 boot 只读时加载；原厂固件 boot 本身可写，不加载模块。

## 功能

- SSH / Telnet 双连接切换、账号密码与无密码登录、Telnet HF3 分块传输与 SHA256 校验（兼容无 `base64`/`xxd`/`awk` 的 POSIX `printf` 八进制回退）。
- 自动读取 `/proc/device-tree/compatible`、DT model、`/tmp/sysinfo/*`、`ubus system board`、`/proc/mtd`，自动匹配机型并校验 ARM64 架构与 boot 分区大小；型号不匹配或存在歧义时拒绝刷写。
- 一键流程：上传安装器 → 远端 SHA256 校验 → `--check` 只读体检 → 只读时自动加载 `mtd-rw` → `--flash`（Slot B → Slot A → Env + 回读校验）→ 自动下载原厂引导备份到 EXE 同目录 `backups/`。
- 原厂固件强刷模式：设备运行原厂固件（无 OpenWrt release、DT compatible 常为 `zte,133`）时自动启用 `--force-board`；或在「原厂固件模式机型」下拉框手动选择 `g1715v5`。若只读体检报告原厂 Stage-2 含 `bootzpon=1`，会二次确认并自动附加 `--force-bootzpon`。
- 成功判定同时兼容普通分支与 bootzpon hook 分支的安装器输出（`DONE! ZWRT U-Boot installed safely` 与 `DONE! ZWRT U-Boot + 22B bootzpon hook + env ... installed!`）；卸载/还原成功判定同样兼容两种原厂引导恢复文案。
- 支持「仅做只读体检 (--check)」「仅测试上传」「卸载/还原原厂引导 (--uninstall)」；默认不自动重启，不修改原厂 Stage-1/Stage-2。

## 使用（G1715V5 原厂系统 → ZWRT U-Boot）

1. 下载 Actions 编译产物 `ZWRT-U-Boot-OneClick-G1715V5-Windows-x64.exe` 并运行。
2. 选择 `● Telnet（明文）`，询问「当前设备是否运行原厂固件？」时选 **是**。
3. 填写设备 IP `192.168.10.1`、端口 `23`、Telnet 用户名 `root` 与原厂密码（工具已预填默认连接参数）；Telnet 仅限可信局域网，若已开启 SSH 可改用 `● SSH`。
4. 在「原厂固件模式机型」选择 `g1715v5 — ZTE/CMCC G1715V5 (ZX279133 FTTR)`，点击「自动检测型号」确认或直接点击「原厂固件刷 U-Boot / 一键刷入 U-Boot」。
5. 体检通过后确认刷写；完成后按提示重启。原厂引导备份保存在 EXE 同目录 `backups/`。
6. 如需排查传输链路，先点「仅测试上传」或「仅做只读体检」（只读、不写 flash）。

## 重新构建与测试

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -buildvcs=false \
  -ldflags "-H=windowsgui -buildid=" -o ZWRT-U-Boot-OneClick-G1715V5-Windows-x64.exe .

go test boards.go device.go mtdrw.go sshclient.go telnetclient.go transfer.go installersource.go telnetflow.go \
  boards_test.go ssh_integration_test.go telnet_integration_test.go transfer_test.go installersource_test.go telnetflow_test.go
```

图标/清单资源位于 `app.ico`、`app.manifest`、`rsrc_windows_amd64.syso`；CI 见 `.github/workflows/build-windows.yml`。

## 免责声明与注意事项

- 本工具会写入设备 Flash 引导分区，存在变砖风险；仅在你拥有或已获授权的设备上使用，并自行承担风险。
- 刷写前先核对机型与 boot 分区大小（G1715V5 为 3 MiB），并保留原厂整片备份；`--force-board` 会绕过 DT compatible 校验，必须人工确认机型。
- Telnet 为明文传输，仅建议在可信局域网使用；优先 SSH。

## 致谢与许可

- 特别致谢 **禹城西** 提供原厂上传思路；感谢上游 `1948067484/zwrt-uboot-oneclick` 与 `1948067484/zwrt-uboot`。
- 本项目源代码采用 [MIT License](LICENSE)；`assets/installers/` 内安装器遵循上游 U-Boot 许可证；内置 `assets/mtd-rw.ko` 为 GPL 内核模块；GUI 使用 `github.com/lxn/walk`，SSH 使用 `golang.org/x/crypto/ssh`。
