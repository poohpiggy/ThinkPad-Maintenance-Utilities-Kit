# V1.20 反汇编 / V1.20 Disassembly

[中文](#zh) · [English](#english)

[下载 x64 完整列表 / Download x64 listings](BootX64-v1.20-disassembly.zip) · [下载 ARM64 完整列表 / Download ARM64 listing](BootAA64-v1.20-disassembly.zip)

<a name="zh"></a>

## 中文

这份列表对应 [`Lenovo-Golden-Key-U1-3.5.78.zip`](../Lenovo-Golden-Key-U1-3.5.78.zip) 中的 `MTMSN/ThinkPad/BootX64t.efi`。它是 ThinkPad Maintenance Utilities **V1.20（X64，`May.12.2023`）** 的 PE32+ x64 EFI 应用，Machine 字段为 `0x8664`，Subsystem 字段为 `10`。

- `BootX64t.efi` SHA-256：`d23f98bb2879e969972210e964c33024a3250dee6a9d54daa96453f5657c5a05`
- `Lenovo-Golden-Key-U1-3.5.78.zip` SHA-256：`bee27965069be358bcb991ca06f393abd796528e2667b58ed1fe2a220999fa92`

解压后从 `layout.tsv` 查看外层 EFI 和 11 个内嵌模块在 `BootX64t.efi` 里的偏移、长度与入口 RVA。可执行区用 Capstone 5.0.7 按 x64 线性反汇编，其他区域按原始字节列出，12 份列表合起来可逐字节重建原文件的 963,800 个字节。

### 内嵌模块清单（11 个）

| 模块 | 外层文件偏移 | 大小（字节） | 入口 RVA | 用途 |
| --- | --- | --- | --- | --- |
| `PLNSRV` | `0x00001CA0` | 133,120 | `0x000049F0` | `1 - Planar service` 换板配置向导 |
| `SERUPDT` | `0x000246E0` | 123,872 | `0x00004420` | `2 - Set system identification`（支持 `C0`、`B0`、`CC`） |
| `CFGUPDT` | `0x00044FB0` | 124,096 | `0x00004FA0` | `4 - Update Configuration Area`（机型名称、ECA、Type11 等） |
| `CHKREFBOOT` | `0x000635B0` | 18,912 | `0x00001170` | 启动盘 / 锁定状态检查（V1.20 新增） |
| `EEP_DUMP` | `0x00067F90` | 25,664 | `0x00001810` | `5 - EEPROM Operations` → `2 - Dump EEPROM` |
| `SRSETUP` | `0x0006E3D0` | 87,552 | `0x00008EC0` | `7 - Backup/Restore BIOS Settings`（V1.20 新增） |
| `FIRMWARECHECKER` | `0x000839D0` | 33,696 | `0x000003A4` | BIOS / ME / ISH 固件版本检查（V1.20 新增） |
| `UNLOCKPDT` | `0x0008BD70` | 77,344 | `0x000030B0` | `6 - PDT`（PDT 解锁与触发更新） |
| `MEMfgTool` | `0x0009EFE0` | 98,176 | `0x000003D0` | 退出 MFG 模式工具（替代 V1.11 的 `UNCONFIGUREME`） |
| `AUTOUUID` | `0x000B6F60` | 39,648 | `0x00001CB0` | `3 - Assign UUID` |
| `EEP_INIT` | `0x000C2740` | 30,912 | `0x000023F0` | `5 - EEPROM Operations` → `1 - Initialize EEPROM` |

### 关键开关与校验地址

| 模块与项目 | 行为说明 | 对照偏移 / RVA |
| --- | --- | --- |
| `BootX64` · INI 与固件检查 | 读取 `tpconfig.ini` 中的 `Skip_Check`、`hide_adv`、`hide_eep_init`；未跳过时调用 `FIRMWARECHECKER` 核对 `N32ET71W` / `N39ET47W` 目标固件。 | `0xD43D4`（`tpconfig.ini`）、`0xD43DF`（`Skip_Check`）、`0xD4423` / `0xD442F`（`FIRMWARECHECKER`）、`0xD44B9`（`hide_adv`）、`0xD4511`（`hide_eep_init`） |
| `SERUPDT` · `C0` / `B0` | `C0` 检查 20 字符（`0x14`），`B0` 检查 `8S` 后 21 字符。 | `0x765E–0x766D` / `0x835F–0x836E`（`C0`），`0x76B5` / `0x83B6`（`B0`） |
| `SERUPDT` · `CC` 国家代码 | V1.20 新增 `Ship to Country Code`（`CC`），调用校验函数 `0x6EE4`，写入时跳过 `C0` 的首字节高位置位（`bts eax, 7`）。 | `0x74D9`、`0x7779`、`0x789F–0x78BA`（调用 `0x6EE4`），`0x832E` |
| `AUTOUUID` · 全 `FF` 判断 | 循环内 `movsx eax, byte ptr [rcx + rax]` 将 `0xFF` 符号扩展为 `-1`，与 `0x000000FF` 比较永远不等，因此全 `FF` 仍触发 `Valid UUID has been already stored.`。 | `0x2CEB–0x2CF4` |

### ARM64 镜像（`bootaa64t.efi`）

`BootAA64-v1.20-disassembly.zip` 对应 `MTMSN/ThinkPad/bootaa64t.efi`（PE32+ ARM64，Machine `0xAA64`，Subsystem `10`，未签名，1,355,776 字节，入口 RVA `0x0A9260`）。全镜像使用 Capstone 5.0.7 按 AArch64 解码，可逐字节重建原文件。

- **SHA-256**：`bce0b48c357f283d7c68167e6766ef55437e6c07cad87a3fe90d1b3a0f8cec8e`
- **区段**：`.text`（`0x001000–0x0C8FFF`，可执行）、`.data`（`0x0C9000–0x148FFF`）、`.reloc`（`0x149000–0x14AFFF`）
- **关键位置**：
  - 主菜单字符串表：`0x0D9AA8–0x0DAC76`（`1 - Planar service` 至 `5 - EERPOM Operations`、`9 - Exit (Shutdown)`）
  - `tpconfig.ini` 开关字符串：`0x0C8998`（`Skip_Check`）、`0x0C89C8`（`tpconfig.ini`）、`0x0C8CB8`（`hide_adv`）、`0x0C8CF8`（`hide_eep_init`）
  - `SERUPDT` 国家代码提示：`0x0C366A`（`Ship to Country`）
  - `AUTOUUID` 全 `FF` 判断：`0x080E00–0x080E24`（`ldrb` 无符号字节加载比对 `0xFF`，全 `FF` 跳转 `0x080CD8` 生成新 UUID；否则加载 `0x0C3DB8` 的 `Valid UUID has been already stored.`）

<a name="english"></a>

## English

These listings cover `MTMSN/ThinkPad/BootX64t.efi` from [`Lenovo-Golden-Key-U1-3.5.78.zip`](../Lenovo-Golden-Key-U1-3.5.78.zip). This is the PE32+ x64 EFI application for ThinkPad Maintenance Utilities **V1.20 (x64, `May.12.2023`)**, with Machine `0x8664` and Subsystem `10`.

- `BootX64t.efi` SHA-256: `d23f98bb2879e969972210e964c33024a3250dee6a9d54daa96453f5657c5a05`
- `Lenovo-Golden-Key-U1-3.5.78.zip` SHA-256: `bee27965069be358bcb991ca06f393abd796528e2667b58ed1fe2a220999fa92`

Start with `layout.tsv` for the outer EFI and each of the 11 embedded images' file offset, size, and entry RVA. Executable sections are linearly disassembled with Capstone 5.0.7 and non-executable ranges are listed as raw bytes. All 12 listings reconstruct the full 963,800 bytes of `BootX64t.efi` byte for byte.

### Embedded modules (11)

| Module | Outer file offset | Size (bytes) | Entry RVA | Role |
| --- | --- | --- | --- | --- |
| `PLNSRV` | `0x00001CA0` | 133,120 | `0x000049F0` | `1 - Planar service` board replacement wizard |
| `SERUPDT` | `0x000246E0` | 123,872 | `0x00004420` | `2 - Set system identification` (`C0`, `B0`, `CC`) |
| `CFGUPDT` | `0x00044FB0` | 124,096 | `0x00004FA0` | `4 - Update Configuration Area` (Brand name, ECA, Type11, etc.) |
| `CHKREFBOOT` | `0x000635B0` | 18,912 | `0x00001170` | Boot media / lock check (new in V1.20) |
| `EEP_DUMP` | `0x00067F90` | 25,664 | `0x00001810` | `5 - EEPROM Operations` → `2 - Dump EEPROM` |
| `SRSETUP` | `0x0006E3D0` | 87,552 | `0x00008EC0` | `7 - Backup/Restore BIOS Settings` (new in V1.20) |
| `FIRMWARECHECKER` | `0x000839D0` | 33,696 | `0x000003A4` | BIOS / ME / ISH firmware version checker (new in V1.20) |
| `UNLOCKPDT` | `0x0008BD70` | 77,344 | `0x000030B0` | `6 - PDT` (PDT unlock and update trigger) |
| `MEMfgTool` | `0x0009EFE0` | 98,176 | `0x000003D0` | Exit MFG mode utility (replaces V1.11 `UNCONFIGUREME`) |
| `AUTOUUID` | `0x000B6F60` | 39,648 | `0x00001CB0` | `3 - Assign UUID` |
| `EEP_INIT` | `0x000C2740` | 30,912 | `0x000023F0` | `5 - EEPROM Operations` → `1 - Initialize EEPROM` |

### Key switches and validation addresses

| Module and item | Behavior | Offset / RVA |
| --- | --- | --- |
| `BootX64` · INI & firmware checker | Reads `Skip_Check`, `hide_adv`, and `hide_eep_init` from `tpconfig.ini`; invokes `FIRMWARECHECKER` against `N32ET71W` / `N39ET47W` baselines unless skipped. | `0xD43D4` (`tpconfig.ini`), `0xD43DF` (`Skip_Check`), `0xD4423` / `0xD442F` (`FIRMWARECHECKER`), `0xD44B9` (`hide_adv`), `0xD4511` (`hide_eep_init`) |
| `SERUPDT` · `C0` / `B0` | Checks 20 characters (`0x14`) for `C0` and 21 characters after `8S` for `B0`. | `0x765E–0x766D` / `0x835F–0x836E` (`C0`), `0x76B5` / `0x83B6` (`B0`) |
| `SERUPDT` · `CC` country code | New `Ship to Country Code` (`CC`) path calling validator `0x6EE4`; skips the first-byte high-bit flag (`bts eax, 7`) used for `C0`. | `0x74D9`, `0x7779`, `0x789F–0x78BA` (calls `0x6EE4`), `0x832E` |
| `AUTOUUID` · all-`FF` check | `movsx eax, byte ptr [rcx + rax]` sign-extends `0xFF` to `-1`, which never equals `0x000000FF`, so an all-`FF` UUID still triggers `Valid UUID has been already stored.`. | `0x2CEB–0x2CF4` |

### ARM64 image (`bootaa64t.efi`)

`BootAA64-v1.20-disassembly.zip` covers `MTMSN/ThinkPad/bootaa64t.efi` (monolithic PE32+ ARM64, Machine `0xAA64`, Subsystem `10`, unsigned, 1,355,776 bytes, entry RVA `0x0A9260`). The listing is decoded with Capstone 5.0.7 (AArch64) and reconstructs the entire binary byte for byte.

- **SHA-256**: `bce0b48c357f283d7c68167e6766ef55437e6c07cad87a3fe90d1b3a0f8cec8e`
- **Sections**: `.text` (`0x001000–0x0C8FFF`, executable), `.data` (`0x0C9000–0x148FFF`), `.reloc` (`0x149000–0x14AFFF`)
- **Key locations**:
  - Main menu strings: `0x0D9AA8–0x0DAC76` (`1 - Planar service` through `5 - EERPOM Operations`, `9 - Exit (Shutdown)`)
  - `tpconfig.ini` keys: `0x0C8998` (`Skip_Check`), `0x0C89C8` (`tpconfig.ini`), `0x0C8CB8` (`hide_adv`), `0x0C8CF8` (`hide_eep_init`)
  - `SERUPDT` country code prompt: `0x0C366A` (`Ship to Country`)
  - `AUTOUUID` all-`FF` check: `0x080E00–0x080E24` (unsigned `ldrb` comparison against `0xFF`; all-`FF` branches to `0x080CD8` to generate a new UUID instead of printing `Valid UUID has been already stored.` at `0x0C3DB8`)
