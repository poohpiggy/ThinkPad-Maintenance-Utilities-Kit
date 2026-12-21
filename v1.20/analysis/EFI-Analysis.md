# ThinkPad Maintenance Utilities V1.20（Golden Key U1 3.5.78）EFI 分析笔记 / EFI Analysis

[中文](#zh) · [English](#english)

<a name="zh"></a>

## 中文

我看的是 [`Lenovo-Golden-Key-U1-3.5.78.zip`](../Lenovo-Golden-Key-U1-3.5.78.zip)（联想 Golden Key U1 v3.5.78）里的 `MTMSN/ThinkPad/BootX64t.efi`（**ThinkPad Maintenance Utilities V1.20，X64，`May.12.2023`**）。这份二进制带有联想原厂 `ThinkPad Product CA 2012` 数字签名（签发者 `Lenovo Ltd. Root CA 2012`），同目录还包含 `bootx64t115.efi`（V1.15，X64，已签名）、`bootaa64t.efi`（V1.20，ARM64，未签名）以及更新至 **2025-09-05** 的 848 行 `plnsrv.ini`。

下面是我对照 V1.11 核对出的 V1.20 关键行为与变化：

| 项目 | V1.20 已确认的行为与相对 V1.11 的变化 |
| --- | --- |
| 内嵌模块数量 | 从 V1.11 的 8 个增加到 **11 个**。新增 `CHKREFBOOT`、`SRSETUP`（BIOS 设置备份/恢复）与 `FIRMWARECHECKER`；原 `UNCONFIGUREME` 替换为 `MEMfgTool`。 |
| 主菜单与配置 | `MTMSN/ThinkPad/tpconfig.ini`（Version 1.01）默认 `hide_adv = 0`、`hide_eep_init = 0`，直接进入高级菜单。菜单在 `1–4` 之后新增 `5 - EEPROM Operations`、`6 - PDT`、`7 - Backup/Restore BIOS Settings`。 |
| 固件版本检查 | 外层 `BootX64t.efi` 启动时检查 `tpconfig.ini` 中的 `Skip_Check`。未跳过时调用 `FIRMWARECHECKER` 核对目标固件（内嵌两组基准：`N32ET71W` / `ME 15.0.23.1706` / `ISH 5.4.2.4469` 与 `N39ET47W` / `ME 15.0.23.1706` / `ISH 5.4.1.4469`）。 |
| 整机 `C0`、板号 `B0` 与国家代码 `CC` | `SERUPDT` 延续 `C0` 20 字符（`1S` 前缀）和 `B0` 23 字符（`8S` 前缀）的校验，并新增 **`CC`（Ship to Country Code）** 写入分支与校验函数。 |
| 机型映射与键盘配置 | 随附 `plnsrv.ini` 覆盖至 2025 年新款机型（如 `E16 Gen 3`、`E14 Gen 7`、`L13 2-in-1 Gen 6 AMD`、`P16s Gen 4 AMD`），默认 `config_kb=1`、`silent_uuid=1`。 |
| 系统 UUID | `AUTOUUID` 在 V1.20 中仍保留与 V1.11 相同的 `movsx` 符号扩展判断（`0x2CEB–0x2CF4`），因此全 `FF` 依然会被当作已有值并提示 `Valid UUID has been already stored.`。 |

使用步骤见 [使用教程](../../Guide.md#zh)；与 V1.11 的旧版对照见 [V1.11 EFI 分析](../../v1.11/analysis/EFI-Analysis.md#zh)。

完整的 11 模块清单、INI 开关地址和字节级反汇编见 [V1.20 参数说明和完整反汇编](README.md#zh)。

<a name="english"></a>

## English

I analyzed `MTMSN/ThinkPad/BootX64t.efi` (**ThinkPad Maintenance Utilities V1.20, x64, `May.12.2023`**) from [`Lenovo-Golden-Key-U1-3.5.78.zip`](../Lenovo-Golden-Key-U1-3.5.78.zip) (Lenovo Golden Key U1 v3.5.78). The x64 binary carries Lenovo's `ThinkPad Product CA 2012` Authenticode signature (issued by `Lenovo Ltd. Root CA 2012`). The same folder also includes `bootx64t115.efi` (V1.15 x64, signed), `bootaa64t.efi` (V1.20 ARM64, unsigned), and an 848-line `plnsrv.ini` updated through **2025-09-05**.

Here are the verified behaviors and changes compared with V1.11:

| Item | What V1.20 does (and what changed from V1.11) |
| --- | --- |
| Embedded modules | Expanded from 8 modules in V1.11 to **11 modules**. Adds `CHKREFBOOT`, `SRSETUP` (BIOS settings backup/restore), and `FIRMWARECHECKER`, and replaces `UNCONFIGUREME` with `MEMfgTool`. |
| Main menu and INI | `MTMSN/ThinkPad/tpconfig.ini` (Version 1.01) defaults to `hide_adv = 0` and `hide_eep_init = 0` (Advanced Menu). After items `1–4`, the menu adds `5 - EEPROM Operations`, `6 - PDT`, and `7 - Backup/Restore BIOS Settings`. |
| Firmware checker | The outer `BootX64t.efi` checks `Skip_Check` in `tpconfig.ini`. Unless skipped, it runs `FIRMWARECHECKER` with two built-in baselines (`N32ET71W` / `ME 15.0.23.1706` / `ISH 5.4.2.4469` and `N39ET47W` / `ME 15.0.23.1706` / `ISH 5.4.1.4469`). |
| `C0`, `B0`, and `CC` | `SERUPDT` keeps the 20-character `C0` (`1S` prefix) and 23-character `B0` (`8S` prefix) checks, and adds a **`CC` (Ship to Country Code)** write path and validator. |
| Model table and keyboard | The bundled `plnsrv.ini` covers models up through 2025 (such as `E16 Gen 3`, `E14 Gen 7`, `L13 2-in-1 Gen 6 AMD`, and `P16s Gen 4 AMD`), with `config_kb=1` and `silent_uuid=1`. |
| System UUID | `AUTOUUID` in V1.20 still has the same `movsx` sign-extension check as V1.11 (`0x2CEB–0x2CF4`), so an all-`FF` UUID still triggers `Valid UUID has been already stored.`. |

For the step-by-step workflow, see the [User Guide](../../Guide.md#english). For the earlier V1.11 analysis, see [V1.11 EFI Analysis](../../v1.11/analysis/EFI-Analysis.md#english).

See the [V1.20 parameter reference and full disassembly](README.md#english) for all 11 modules, INI switch addresses, and byte-verified listings.
