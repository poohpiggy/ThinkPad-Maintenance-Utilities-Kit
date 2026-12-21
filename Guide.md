# ThinkPad Maintenance Utilities V1.11 使用教程 / User Guide

[中文](#zh) · [English](#english)

<a name="zh"></a>

## 中文

这是我整理的 ThinkPad 换板笔记，从制作维护 U 盘写到恢复机器信息和读回核对。主要以 [`v1.11/n1ctm07w.zip`](v1.11/n1ctm07w.zip) 里的 **ThinkPad Maintenance Utilities V1.11（X64）** 为例，仓库同时在 [`v1.20/`](v1.20/) 收录了包含 **V1.20（X64，`May.12.2023`）** 与 2025 年机型 `plnsrv.ini` 的完整 **Lenovo Golden Key U1 3.5.78**（[`v1.20/Lenovo-Golden-Key-U1-3.5.78.zip`](v1.20/Lenovo-Golden-Key-U1-3.5.78.zip)）。

先翻一下对应型号的 Lenovo《硬件维护手册》。有些机型用其他版本，或指定使用 System Board Self-Repair Tool。

想看工具内部是怎么判断的，可以翻 [V1.11 EFI 分析笔记](v1.11/analysis/EFI-Analysis.md#zh) 或 [V1.20 EFI 分析笔记](v1.20/analysis/EFI-Analysis.md#zh)。

### 一、准备设备信息

先从原机 BIOS、机身标签或维修记录抄下整机信息。更换过主板时，从**实际装入的主板**标签或对应维修记录取得主板条码。

| 项目 | 从哪里取得 |
| --- | --- |
| 机器类型型号（MTM）及整机序列号（S/N） | 机身标签、旧板 BIOS 或维修记录。按机型要求组合成 `C0` 的写入值。 |
| 主板条码（`B0`） | 当前主板标签或维修记录。若该机型使用 `8S` 条码，记下包含 `8S` 前缀的完整字符串。 |
| 机型名称（`Brand name`） | 联想机型资料或旧板读出的产品名称。记下原有大小写和空格。 |
| 系统 UUID | 从现有 BIOS 或系统读出并记录。仅在新板缺少有效 UUID 时生成。 |
| 键盘语言 ID（部分 2020 年及之后机型） | 若机型换板后要求在 BIOS 中写入键盘语言 ID（例如 T490、X13 / X13 Yoga、L14/L15、T14s、T14/T15、X1 Yoga Gen 5、X1 Carbon Gen 8 等），记下对应的四位十六进制 ID（美式英语为 `0409`，完整对照表见包内 `plnsrv.ini` 的 `[Keyboard]` 节）。 |

准备一只已经备份或可清空的 U 盘。联想官方维护盘指南强烈建议使用**容量最小**的 U 盘（制盘工具格式化为 FAT），并按目标 ThinkPad 的接口准备 USB-A 或 USB-C U 盘（部分机型仅提供 USB-C 接口）。如果机器尚未更新到最新可用 BIOS，按官方建议先更新 BIOS。接上目标 ThinkPad 的电源适配器，写入过程中保持供电。

### 二、在 Windows 制作维护 U 盘

1. 将 `n1ctm07w.zip` 完整解压到一个文件夹。解压目录下应有 `usbfmtpw.exe`、`USBFMT.INI`、`plnsrv.ini`、`tpconfig.ini` 和 `EFI\Boot\BootX64.efi`。运行制盘工具时，让 `USBFMT.INI` 和 `EFI` 目录留在 `usbfmtpw.exe` 同级。

   ![解压后的目录结构](images/extracted-folder.png)

2. 先拔掉电脑上其他无关的 U 盘，再插入要制作的 U 盘。在资源管理器确认盘符和容量，运行 `usbfmtpw.exe`。如果 Windows 提示需要提升权限，用管理员身份重新打开程序。
3. 在 `USB Format for FAT` 窗口选定刚确认的 U 盘盘符（保持勾选 `UEFI`），点 `Start`。核对确认框里的盘符，再点 `OK`。**格式化会清空所选 U 盘。**

   ![USB Format for FAT 窗口](images/usbfmtpw-window.png)

4. 等待 `Format Complete` 或格式化成功提示。回到资源管理器打开 U 盘，卷标显示为 `LENOVOBIOS`。例如 U 盘盘符是 `E:`，引导文件应位于 `E:\EFI\Boot\BootX64.efi`。`usbfmtpw.exe` 不会自动复制配置文件，需把解压目录中的 `plnsrv.ini` 和 `tpconfig.ini` 直接复制到 **U 盘根目录**（不要放进子文件夹）。如需启用含 `Planar service` 的高级菜单，可把 U 盘根目录 `tpconfig.ini` 中的 `hide_adv=1` 改为 `hide_adv=0`，或使用联想 [Advanced Menu Config（DS545236）](https://support.lenovo.com/us/en/downloads/DS545236)（解压密码 `Lenovo`），同样只把文件放到根目录。完成后安全弹出 U 盘。

   ![U 盘根目录正确与错误结构对照](images/usb-root-layout.png)

> 如果使用 [`v1.20/Lenovo-Golden-Key-U1-3.5.78.zip`](v1.20/Lenovo-Golden-Key-U1-3.5.78.zip)（完整 Golden Key U1）：用 `usbfmtpw.exe` 格式化时文件系统选 **FAT32**，完成后把压缩包内的全部文件解压复制到 U 盘根目录（提示重复文件选覆盖）；从 U 盘启动后，在 U1 菜单选择 `MTM/SN/PN/UUID Flash Tool` 即可自动进入 ThinkPad Maintenance Utilities V1.20（x64 机型运行 `BootX64t.efi`，ARM64 机型运行 `bootaa64t.efi`）。

### 三、从维护 U 盘启动

1. 在关机状态插入维护 U 盘。开机出现 ThinkPad 标志时，按该机型维护手册指定的按键。部分机型在标志画面按 `Esc` 进入维护工具。
2. 如果机型支持从启动菜单选择设备，可在标志画面按 `F12`，选择 U 盘的 UEFI 启动项（部分 U 盘主控在菜单里可能显示为 `USB FDD` 或类似名称）。如果 BIOS 提供 `UEFI/Legacy Boot` 选项，按机型手册使用 `UEFI Only`。
3. 看到 `ThinkPad Maintenance Utilities V1.11(X64)` 后，按屏幕上的英文菜单名称选择。这份压缩包的 `tpconfig.ini` 配置为传统菜单，编号如下。

| 传统菜单 | 用途 |
| --- | --- |
| `1 - Set system identification` | 读取、写入和删除 `C0`、`B0` |
| `2 - Assign UUID` | 为缺少有效 UUID 的主板生成 UUID |
| `3 - Update Configuration Area` | 读取和写入机型名称 |
| `9 - Exit (Shutdown)` | 退出并关机 |

如果屏幕第一项显示 `1 - Planar service`（换板配置向导），上表前三项在该界面依次排在 `2`、`3`、`4`。例如，写整机序列号或主板条码时，直接选 `Set system identification`。

![高级菜单界面示例](images/advanced-menu.jpg)

> 版本差异说明：联想 2023 年发布的官方 SMSC 维护盘指南以 V1.15 / V1.20 为例，菜单中额外包含 `EEPROM Operations`、`PDT`、`Backup/Restore BIOS Settings`，`Set system identification` 支持写入 `CC`（Ship to Country Code），且在 X1 Carbon Gen 9 / X1 Yoga Gen 6 / X13 Yoga Gen 2 上会先弹出固件版本检查（需在 `tpconfig.ini` 取消 `;Skip_Check = 1` 注释跳过）。仓库的 [`v1.11/`](v1.11/) 不含固件版本检查画面与 `CC` 提示；需要这些新特性或 2025 年新款机型 `plnsrv.ini` 时，可直接使用 [`v1.20/`](v1.20/)。

### 四、读取和恢复整机序列号与主板条码

`C0` 和 `B0` 都在 `Set system identification`，使用同一套读写菜单。每次确认前看清设备类型和待写内容。

![Set system identification 菜单](images/serupdt-menu.png)

#### 整机序列号和 MTM（C0）

1. 进入 `Set system identification`，选 `2 - Read S/N data from EEPROM`，查看并记录现有 `C0`。与原机资料一致的话，直接保留。（下图取自新版官方指南，末尾的 `CC` 仅在新版中出现。）

   ![Read S/N data from EEPROM 读回示例](images/serupdt-read.png)
2. **`C0` 的填写格式是 `1S` 开头 + `Type` 码 + `SN` 码。** 三段直接拼接，保留前导零。`Type` 码通常填完整的机器类型型号（MTM），`SN` 码填原机的整机序列号。V1.11 对 `1S` 开头的 `C0` 字符串检查总长度 **20 个字符**，其中包含前缀。若标签另列 Product ID，按该机型的维修资料选择对应的值。

   以下用虚构号码演示拼接。`20S0` 是示例的前四位机器类型，`20S0002ABC` 才是完整的 `Type` 码。

   | `Type` 码 | `SN` 码 | `C0` 完整输入 |
   | --- | --- | --- |
   | `20S0002ABC`（10 位） | `PF00TEST`（8 位） | `1S20S0002ABCPF00TEST`（20 个字符） |

3. `C0` 为空时，选 `1 - Add S/N data to EEPROM`。看到 `Enter the Device Type number` 时输入 `C0` 并回车，看到 `Enter the Serial Number` 时输入拼好的完整字符串并回车。
4. 若工具提示同类型数据已存在，先读回确认。只有在确认现有 `C0` 错误、已记录原值且已核对正确替换值后，才选 `3 - Delete S/N data from EEPROM` 并输入 `C0`，随后重新执行新增。写入成功后再用 `Read S/N data from EEPROM` 核对。

#### 主板条码（B0）

1. 在同一菜单选 `2 - Read S/N data from EEPROM`，读取 `B0`，与当前主板标签核对。条码一致就保留。
2. `B0` 为空时，选 `1 - Add S/N data to EEPROM`，设备类型输入 `B0`，回车后输入当前主板的完整序列条码。V1.11 写入 `8S` 格式时要求前缀后有 **21 个字符**，连同 `8S` 共 23 个字符。若标签长度不同，先核对机型资料和工具版本。主板标签上的 FRU P/N 用于识别备件型号，填写时认准序列条码。
3. 如需更正已存在的错误条码，先记录原值并确认新值，再用 `3 - Delete S/N data from EEPROM` 删除 `B0`，随后新增正确条码。写完读回 `B0`，逐字符与板上标签核对。

### 五、恢复机型名称

1. 从主菜单进入 `Update Configuration Area`，选择 `2 - Brand name`，再选 `2 - Read brand name from EEPROM`。先记录现有名称。正确的话，保留现有值。
2. 需要补写或更正时，进入 `1 - Write brand name to EEPROM`。下面两种方式写入同一个名称字段，按机型需要选一种。

   | 输入方式 | 填写示例 |
   | --- | --- |
   | `1 - ThinkPad brand name` | 填 `X1 Carbon Gen 9`。工具添加 `ThinkPad ` 前缀。 |
   | `2 - Special brand name` | 填完整名称，例如 `ThinkPad X1 Carbon Gen 9`。 |

3. 回车后检查工具预览的完整名称，确认无误再输入 `Y`。写入结束后返回 `Read brand name from EEPROM` 复核。名称示例对应 X1 Carbon Gen 9，维修其他型号时使用对应的产品名称。

### 六、补齐系统 UUID

1. 仅在确认新主板缺少有效 UUID 时，从主菜单进入 `Assign UUID`。V1.11 只在读到 16 字节全零时继续生成 UUID。已有值会显示 `Valid UUID has been already stored.`，全 `FF` 也会触发这条提示。遇到异常占位值时，按该机型的维修流程处理。
2. 在 `Change UUID. OK? [Y/N]` 提示处输入 `Y` 写入 UUID，并记录生成的值。若出现 `Written data is unmatch`，表示读回校验失败，即使工具随后仍显示 UUID。重启后按下一节读回复核。

### 可选：使用 `Planar service` 换板向导（高级菜单）

如果你在 `tpconfig.ini` 中将 `hide_adv` 设为 `0` 启用了高级菜单，可以直接用 `1 - Planar service` 一次完成多项写入，细节见 [PLNSRV 分析](v1.11/analysis/modules/PLNSRV.md#zh)。

1. 进入 `1 - Planar service`，先按屏幕提示输入完整 `C0`（以 `1S` 开头，共 20 字符）并回车。

   ![Planar service 输入 1S 整机序列号](images/planar-service-sn.jpg)

2. 工具会用前四位机器类型去查 `plnsrv.ini` 的 `[brand name]` 并显示匹配到的机型名称，确认无误输入 `1` 并回车。

   ![Planar service 确认机型名称](images/planar-service-brand.jpg)

3. 若该机型固件要求配置键盘语言且 `plnsrv.ini` 中 `config_kb=1`，按提示输入四位十六进制键盘语言 ID（如 `0409`）。
4. 随后确认是否生成新 UUID，并在最终汇总页 `Please confirm(1=YES, 0=NO & Go Back)` 输入 `1` 统一写入。完成后按 `9` 退出并关机。

   ![Planar service 汇总确认与写入结果](images/planar-service-confirm.jpg)

> Intel AMT 清除流程（参考联想官方 SMSC 指南）：需要清除新板 Intel AMT 时，官方流程会先用 `Planar service` 写入一条临时 `C0`（`1S` + 正确的 MTM + 8 位随机字母），按 `9` 关机后重新开机；机器可能显示 `Unconfiguration in Process` 并自动重启数次，等待全部重启完成并进入系统登录界面后，再次从维护 U 盘启动，按上述步骤重新写入机身底部标签上的真实 MTM 和序列号。

### 七、重启复核

1. 退出工具并拔掉 U 盘。开机按 `F1` 进入 BIOS，核对可见的 MTM、整机 S/N 和 UUID，再确认正常启动且相关开机报错消失。
2. 主板条码以工具的 `B0` 读回值和实物标签为准。机型名称以 `Read brand name from EEPROM` 读回为准，也可以对照系统显示的产品名称。
3. 解压下载包后，在 Windows 上双击 [Get-ThinkPadIdentity.cmd](Get-ThinkPadIdentity.cmd)。窗口显示 MTM、产品名称、整机序列号、UUID、主板型号和主板序列号，按任意键关闭。部分机型只公开部分字段，板号仍以维护工具和主板标签为准。

### 常见问题

| 现象 | 检查方法 |
| --- | --- |
| 启动菜单找不到 U 盘 | 检查 `EFI\Boot\BootX64.efi` 是否在 U 盘根目录下的对应路径，确认启用了 USB 启动和 UEFI，再按机型手册选择启动入口。 |
| 启动时提示 `Secure Boot` 或签名错误 | 查该机型手册允许的启动方式与维护包版本。若因维护调整过固件设置，操作完后恢复原设置。 |
| 能进入工具，但写入提示 `Write Protected` 或 `Access is denied` | 确认 U 盘由包内制盘工具制作，并核对该机型的维护启动方式和工具版本。问题持续时，记录完整报错并停止写入。 |
| 出现同类型数据已存在或长度不正确的提示 | 已存在时先读回并比对。长度不正确时核对设备类型、前缀、MTM 或 Product ID 和原始条码，以机型资料和工具提示为准。 |
| 提示 `The device type conflicts with ...` | 先读回现有记录。V1.11 将 `C0` 与 `20`、`B0` 与 `40` 分别视为冲突。核对机型资料后再决定如何处理。 |
| BIOS 仍报告机器类型、序列号或 UUID 无效 | 读回对应项目，确认写入成功且内容逐字吻合。避免用 `Initialize EEPROM` 处理单一字段错误，它会清除机器标识及其他配置。 |

## English

These are my notes on restoring machine information after a ThinkPad system board replacement. The walkthrough uses **ThinkPad Maintenance Utilities V1.11 (x64)** in [`v1.11/n1ctm07w.zip`](v1.11/n1ctm07w.zip), from making the USB drive to checking the values afterward. The repository also includes the full **Lenovo Golden Key U1 3.5.78** package ([`v1.20/Lenovo-Golden-Key-U1-3.5.78.zip`](v1.20/Lenovo-Golden-Key-U1-3.5.78.zip)) with **V1.20 (x64, `May.12.2023`)** and a 2025 `plnsrv.ini`.

Check the Lenovo Hardware Maintenance Manual for your exact model first. Some models call for a different version or the System Board Self-Repair Tool. For details on what the binaries do with the values you enter, see the [V1.11 EFI analysis notes](v1.11/analysis/EFI-Analysis.md#english) or [V1.20 EFI analysis notes](v1.20/analysis/EFI-Analysis.md#english).

### 1. Gather the original information

Record the original system information from the BIOS, the case label, or the repair record. For the board barcode, use the label on the **board you actually installed** or its repair record.

| Item | Where to find it |
| --- | --- |
| Machine Type Model (MTM) and system serial number (S/N) | Case label, old board's BIOS, or repair record. Together they make up the `C0` value. |
| Board barcode (`B0`) | Replacement board label or repair record. If it uses an `8S` barcode, copy the entire string, including `8S`. |
| Product name (`Brand name`) | Lenovo's model documentation or the name read from the old board. Keep the original capitalization and spaces. |
| System UUID | Read it from the BIOS or the operating system. Generate one when the new board is missing a valid UUID. |
| Keyboard language ID (select 2020+ models) | Some models released in 2020 and later require entering a four-digit hex keyboard language ID after board replacement (for example, T490, X13 / X13 Yoga, L14/L15, T14s, T14/T15, X1 Yoga Gen 5, and X1 Carbon Gen 8). US English is `0409`; see `[Keyboard]` in `plnsrv.ini` for the full list. |

Use a USB drive you can erase. Lenovo's official SMSC installation guide strongly recommends using the **smallest capacity** USB flash drive available (the formatter uses FAT) and picking a USB-A or USB-C drive matching the ThinkPad's ports (some models only have USB-C). If the system is not already on the latest available BIOS, Lenovo recommends updating it first. Keep the ThinkPad plugged into AC power while writing the values.

### 2. Make the maintenance USB drive in Windows

1. Extract all of `n1ctm07w.zip` to a folder. It should contain `usbfmtpw.exe`, `USBFMT.INI`, `plnsrv.ini`, `tpconfig.ini`, and `EFI\Boot\BootX64.efi`. Keep `USBFMT.INI` and the `EFI` folder next to `usbfmtpw.exe` when you run it.

   ![Extracted folder structure](images/extracted-folder.png)

2. Unplug all other USB flash drives first, then plug in the target USB drive. Check its drive letter and capacity in File Explorer, then run `usbfmtpw.exe`. Run it as administrator if Windows asks for elevation.
3. In `USB Format for FAT`, select the drive letter you checked (keep `UEFI` checked) and click `Start`. Check it again in the confirmation dialog and click `OK`. **Formatting erases the selected USB drive.**

   ![USB Format for FAT window](images/usbfmtpw-window.png)

4. Wait for `Format Complete` or the success message. Open the USB drive in File Explorer. Its volume label will be `LENOVOBIOS`, and for drive `E:`, the boot file should be at `E:\EFI\Boot\BootX64.efi`. `usbfmtpw.exe` does not copy the INI files automatically, so copy `plnsrv.ini` and `tpconfig.ini` from the extracted folder directly to the **root of the USB drive** (not inside a subfolder). To enable the Advanced Menu with `Planar service`, set `hide_adv=0` in `tpconfig.ini` on the USB root, or extract Lenovo's [Advanced Menu Config (`DS545236`)](https://support.lenovo.com/us/en/downloads/DS545236) (unzip password `Lenovo`) directly into the USB root without creating a subfolder. Eject the drive when finished.

   ![Correct vs. incorrect USB root layout](images/usb-root-layout.png)

> If you use [`v1.20/Lenovo-Golden-Key-U1-3.5.78.zip`](v1.20/Lenovo-Golden-Key-U1-3.5.78.zip) (full Golden Key U1): select **FAT32** in `usbfmtpw.exe`, then extract and copy all contents of the archive to the USB root (overwriting existing files when prompted). After booting from the USB drive, choose `MTM/SN/PN/UUID Flash Tool` to launch ThinkPad Maintenance Utilities V1.20 (`BootX64t.efi` on x64 ThinkPads, `bootaa64t.efi` on ARM64 ThinkPads).

### 3. Start the maintenance utility

1. With the ThinkPad off, plug in the maintenance USB drive. Power on and use the startup key given in your model's maintenance manual. Some models enter the utility when you press `Esc` at the ThinkPad logo.
2. If your model supports a boot menu, press `F12` at the logo and select the UEFI entry for the USB drive (depending on the drive vendor, it may appear as `USB FDD` or a similar name). If your BIOS offers `UEFI/Legacy Boot`, follow the model's manual for using `UEFI Only`.
3. When you see `ThinkPad Maintenance Utilities V1.11(X64)`, select entries by their names. The included `tpconfig.ini` selects the traditional menu.

| Traditional menu | What it does |
| --- | --- |
| `1 - Set system identification` | Read, add, or delete `C0` and `B0`. |
| `2 - Assign UUID` | Generate a UUID when the board has none. |
| `3 - Update Configuration Area` | Read or write the product name. |
| `9 - Exit (Shutdown)` | Exit and power off. |

If the first item is `1 - Planar service`, the first three functions in the table appear at `2`, `3`, and `4`. To work on a system serial number or a board barcode, look for `Set system identification`.

![Advanced menu example](images/advanced-menu.jpg)

> Version differences: Lenovo's June 2023 SMSC installation guide shows newer releases (V1.15 / V1.20), which add menu items such as `EEPROM Operations`, `PDT`, and `Backup/Restore BIOS Settings`, support `CC` (Ship to Country Code) under `Set system identification`, and display a firmware version checker on ThinkPad X1 Carbon Gen 9, X1 Yoga Gen 6, and X13 Yoga Gen 2 (bypassed in those releases by uncommenting `;Skip_Check = 1` in `tpconfig.ini`). [`v1.11/`](v1.11/) does not include that firmware checker or the `CC` prompt; use [`v1.20/`](v1.20/) when you need those features or the 2025 `plnsrv.ini`.

### 4. Restore the system serial number and board barcode

Both `C0` and `B0` use `Set system identification`. Check the device type and the value before entering it.

![Set system identification menu](images/serupdt-menu.png)

#### System serial number and MTM (`C0`)

1. Open `Set system identification` and choose `2 - Read S/N data from EEPROM`. Record the current `C0`. Keep it if it matches the original machine information. (The screenshot below comes from a newer Lenovo guide; `CC` only appears in newer versions.)

   ![Read S/N data from EEPROM output example](images/serupdt-read.png)
2. **Build `C0` as `1S` + `Type` + `SN`.** Join the three parts directly and keep any leading zeroes. `Type` is usually the full MTM. `SN` is the original system serial number. V1.11 checks for **20 characters** including `1S`. If the label also lists a Product ID, check your model's maintenance documentation for which value to use.

   This example uses made-up values. `20S0` is the four-character machine type, and `20S0002ABC` is the full `Type` value.

   | `Type` | `SN` | Full `C0` input |
   | --- | --- | --- |
   | `20S0002ABC` (10 characters) | `PF00TEST` (8 characters) | `1S20S0002ABCPF00TEST` (20 characters) |

3. If `C0` is empty, choose `1 - Add S/N data to EEPROM`. At `Enter the Device Type number`, enter `C0` and press Enter. At `Enter the Serial Number`, enter the complete string and press Enter.
4. If a record already exists, read it first. If it is wrong, record the old value and check the replacement before selecting `3 - Delete S/N data from EEPROM` and entering `C0`. Add the correct value, then read it back with `Read S/N data from EEPROM`.

#### System board barcode (`B0`)

1. In the same menu, choose `2 - Read S/N data from EEPROM` and compare the `B0` value with the label on the installed board. Keep the value if it matches.
2. If `B0` is empty, choose `1 - Add S/N data to EEPROM`. Enter `B0`, press Enter, and enter the complete serial barcode. For `8S` barcodes, V1.11 expects **21 characters after `8S`**, for a total of 23. If your label has a different length, check the model documentation and utility version. Use the serial barcode from the label. The FRU P/N identifies the part model.
3. To correct an existing barcode, record the old value and check the replacement first. Use `3 - Delete S/N data from EEPROM` to delete `B0`, then add the correct value. Read it back and check it against the label character by character.

### 5. Restore the product name

1. From the main menu, choose `Update Configuration Area`, then `2 - Brand name`, then `2 - Read brand name from EEPROM`. Record the current name and keep it if it is correct.
2. To add or correct it, choose `1 - Write brand name to EEPROM`. Both options below write to the same field. Pick the one you need.

   | Option | Example input |
   | --- | --- |
   | `1 - ThinkPad brand name` | Enter `X1 Carbon Gen 9`. The utility adds `ThinkPad `. |
   | `2 - Special brand name` | Enter the full name, such as `ThinkPad X1 Carbon Gen 9`. |

3. Press Enter and check the full name in the preview. Enter `Y` to confirm, then use `Read brand name from EEPROM` to check the result. Use the correct name for the model you're repairing.

### 6. Assign a system UUID

1. If the replacement board has no valid UUID, choose `Assign UUID`. V1.11 proceeds only when it reads 16 zero bytes. An existing value produces `Valid UUID has been already stored.` An all-`FF` value also produces this message. For a placeholder like this, check the model's repair procedure.
2. At `Change UUID. OK? [Y/N]`, enter `Y` and record the generated UUID. `Written data is unmatch` means the readback comparison failed, even if the utility goes on to display a UUID. After restarting, check the stored value as described below.

### Optional: Using the `Planar service` wizard (Advanced Menu)

If you enabled the Advanced Menu by setting `hide_adv=0` in `tpconfig.ini`, `1 - Planar service` runs a guided flow that writes multiple fields together. See [PLNSRV notes](v1.11/analysis/modules/PLNSRV.md#english) for the internal stages.

1. Choose `1 - Planar service` and enter the full 20-character `C0` value starting with `1S`, then press Enter.

   ![Planar service entering 1S serial number](images/planar-service-sn.jpg)

2. The wizard looks up the four-character machine type in `[brand name]` inside `plnsrv.ini` and displays the matched product name. Enter `1` to accept it.

   ![Planar service confirming brand name](images/planar-service-brand.jpg)

3. If the system's firmware requires a keyboard language ID and `config_kb=1` is set in `plnsrv.ini`, enter the four-digit hex keyboard language ID (such as `0409`).
4. Confirm UUID generation if prompted, then review the summary and enter `1` at `Please confirm(1=YES, 0=NO & Go Back)` to write all pending values. Enter `9` to exit and power off.

   ![Planar service final confirmation and write result](images/planar-service-confirm.jpg)

> Intel AMT clear procedure (from Lenovo's SMSC guide): When clearing Intel AMT on a replacement board, Lenovo's procedure runs `Planar service` twice. First enter a dummy `C0` (`1S` + the correct MTM + 8 random letters), exit with `9` to power off, and power the system back on. It may display `Unconfiguration in Process` and reboot several times—let it finish booting to the logon screen, then boot back into the Maintenance Utility and re-enter the real MTM and serial number from the base cover label.

### 7. Verify after restarting

1. Exit the utility and remove the USB drive. At startup, press `F1` to enter the BIOS and check the MTM, system serial number, and UUID it displays. Then confirm the machine boots and the related startup error is gone.
2. Compare `B0` from the maintenance utility with the physical board label. Use `Read brand name from EEPROM` to check the product name and compare it with what the OS displays if useful.
3. After extracting the download, double-click [Get-ThinkPadIdentity.cmd](Get-ThinkPadIdentity.cmd) in Windows. It displays the MTM, product name, system serial number, UUID, board product, and board serial number. Press any key to close the window. Some models expose only part of this information. Check the board barcode using the maintenance utility and the board label.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| USB drive is missing from the boot menu | Check for `EFI\Boot\BootX64.efi` on the drive, confirm USB boot and UEFI are enabled, and check the model's instructions for starting the utility. |
| Secure Boot or signature error | Check which boot method and utility version the model's manual specifies. Restore any firmware settings you changed for the repair afterward. |
| Utility starts but says `Write Protected` or `Access is denied` | Check that the USB drive was made with the included formatter and that you used the model's maintenance entry point and tool version. If the message persists, record it and stop writing. |
| A record already exists or the length is wrong | Read existing records before changing them. For a length error, check the device type, prefix, MTM or Product ID, and the original barcode against the model documentation and prompt. |
| `The device type conflicts with ...` | Read the existing records. V1.11 treats `C0` and `20` as conflicting, as well as `B0` and `40`. Check the model documentation before changing them. |
| The BIOS still reports an invalid MTM, serial number, or UUID | Read the relevant value back and check it character by character. `Initialize EEPROM` clears machine identifiers and other settings, so use the field's own menu for a single-value repair. |

## 参考来源 / References

- 我找到 `n1ctm07w.zip` 的帖子 / Where I found `n1ctm07w.zip` · [MODXI · Golden Key U1 Tool](https://modxi.com/threads/golden-key-u1-tool-dmi-editor-laptop-lenovo-boot-usb.2004/)
- [Lenovo SMSC · Maintenance Disk Installation（2023-06-23）](https://p2-ofp.static.pub/SMSC/guides_maintenancedisk_installation.pdf)
- [Lenovo Advanced Menu Config（DS545236）](https://support.lenovo.com/us/en/downloads/DS545236)
- [Lenovo ThinkPad Maintenance Utilities 支持入口](https://support.lenovo.com/us/en/downloads/ds102472)
- [Lenovo ThinkPad X1 Carbon Gen 9 官方手册下载页](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-x-series-laptops/thinkpad-x1-carbon-9th-gen-type-20xw-20xx/document-userguide)
- [Lenovo X1 Carbon Gen 9 和 X1 Yoga Gen 6 用户指南](https://download.lenovo.com/pccbbs/mobiles_pdf/x1_carbon_gen9_x1_yoga_gen6_ug_en.pdf)
- [Lenovo LSTC FAQ 中的 U1 制盘说明](https://seservice.lenovo.com/static_file/Istc_Depository/lstc_FAQ.htm)
- [Lenovo Golden Key U1 版本记录（3.1.6 条目）](https://seservice.lenovo.com/static_file/download2/gku1/U1_Readme.html)
- [Pragalbha-Patil 的 Lenovo U1 Tool 制盘说明](https://github.com/Pragalbha-Patil/lenovo-u1-tool/blob/master/README.md)
- [iuuniang 的 Lenovo U1 Tool 制盘及整机序列号填写示例](https://github.com/iuuniang/Lenovo-U1-Tool/blob/main/README.md)
- [迅维网 · ThinkPad 手动刷号 · 机型名称](https://www.chinafix.com/thread-1353755-1-1.html)
- [迅维网 · ThinkPad 手动刷号 · 主板条码](https://www.chinafix.com/thread-1353757-1-1.html)
- [迅维网 · ThinkPad 手动刷号 · 整机序列号](https://www.chinafix.com/thread-1353756-1-1.html)
- [迅维网 · ThinkPad 手动刷号 · UUID](https://www.chinafix.com/thread-1353754-1-1.html)
- [专门网 · UEFI 版 HMD ThinkPad Maintenance Utilities（Linux 写盘）](https://www.thinkpad.com.cn/thread-1999053-1-1.html)
- [Microsoft Learn · Win32_ComputerSystemProduct](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-computersystemproduct) 与 [Win32_BaseBoard](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-baseboard)
