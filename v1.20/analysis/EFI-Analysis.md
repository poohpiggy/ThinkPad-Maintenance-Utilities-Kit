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
| 系统 UUID | x64 版 `AUTOUUID` 在 V1.20 中仍保留与 V1.11 相同的 `movsx` 符号扩展判断（`0x2CEB–0x2CF4`），因此全 `FF` 依然会被当作已有值并提示 `Valid UUID has been already stored.`。**ARM64 版不同**（见下文）。 |

### ARM64 版（`bootaa64t.efi`）对比结论

同目录的 `MTMSN/ThinkPad/bootaa64t.efi`（**V1.20 ARM64，`May.12.2023`**，1,355,776 字节，Machine `0xAA64`，未签名）面向 ThinkPad X13s 等 ARM64 机型，与 x64 版有几处明显差异：

- **单镜像静态链接**：不像 x64 版那样内嵌 11 个独立 PE，ARM64 版把 `PLNSRV`、`SERUPDT`（含 `CC`）、`CFGUPDT`、`AUTOUUID`、`EEP_DUMP`、`EEP_INIT`、`CHKREFBOOT`、`SRSETUP` 全部静态链接在单个 PE 镜像内（`.text` / `.data` / `.reloc`，入口 RVA `0x0A9260`）。
- **无 Intel x86 专用模块**：不包含 `FIRMWARECHECKER`、`UNLOCKPDT` 和 `MEMfgTool`；主菜单项为 `1 - Planar service`、`2 - Set system identification`、`3 - Assign UUID`、`4 - Update Configuration Area`、`5 - EERPOM Operations`（原镜像拼写如此）与 `9 - Exit (Shutdown)`。
- **全 `FF` UUID 可正常进入生成流程**：由于 ARM64 ABI 下 `char` 默认为无符号类型，编译器在 `0x80E00–0x80E24` 使用 `ldrb`（无符号字节加载）逐字节比对 `0xFF`；16 字节全 `FF` 时会直接跳转到 `0x80CD8` 进入生成流程，而不会像 x64 版那样误判为已有 UUID。

使用步骤见 [使用教程](../../Guide.md#zh)；与 V1.11 的旧版对照见 [V1.11 EFI 分析](../../v1.11/analysis/EFI-Analysis.md#zh)。

完整的 x64 与 ARM64 反汇编列表、11 模块清单和地址见 [V1.20 参数说明和完整反汇编](README.md#zh)。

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
| System UUID | On x64, `AUTOUUID` in V1.20 still has the same `movsx` sign-extension check as V1.11 (`0x2CEB–0x2CF4`), so an all-`FF` UUID still triggers `Valid UUID has been already stored.`. **ARM64 behaves differently** (see below). |

### ARM64 build (`bootaa64t.efi`) comparison

`MTMSN/ThinkPad/bootaa64t.efi` (**V1.20 ARM64, `May.12.2023`**, 1,355,776 bytes, Machine `0xAA64`, unsigned) targets ARM64 ThinkPads such as the X13s and differs from the x64 build in several ways:

- **Monolithic binary**: Unlike the x64 build with 11 embedded PEs, the ARM64 build statically links `PLNSRV`, `SERUPDT` (including `CC`), `CFGUPDT`, `AUTOUUID`, `EEP_DUMP`, `EEP_INIT`, `CHKREFBOOT`, and `SRSETUP` into one PE image (`.text` / `.data` / `.reloc`, entry RVA `0x0A9260`).
- **No Intel x86-only modules**: Omits `FIRMWARECHECKER`, `UNLOCKPDT`, and `MEMfgTool`. Its main menu lists `1 - Planar service`, `2 - Set system identification`, `3 - Assign UUID`, `4 - Update Configuration Area`, `5 - EERPOM Operations` (original spelling in the binary), and `9 - Exit (Shutdown)`.
- **All-`FF` UUID proceeds to generation**: Because `char` is unsigned under the AArch64 ABI, the compiler emits `ldrb` (unsigned byte load) when checking all 16 bytes against `0xFF` at `0x80E00–0x80E24`. An all-`FF` UUID branches to `0x80CD8` to generate a new UUID instead of falsely reporting `Valid UUID has been already stored.`.

For the step-by-step workflow, see the [User Guide](../../Guide.md#english). For the earlier V1.11 analysis, see [V1.11 EFI Analysis](../../v1.11/analysis/EFI-Analysis.md#english).

See the [V1.20 parameter reference and full disassembly](README.md#english) for both the x64 and ARM64 byte-verified listings and addresses.
