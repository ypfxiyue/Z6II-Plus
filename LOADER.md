# 首次安装｜先刷入上游加载器，再放入 Z6II-Plus 模块

> [!CAUTION]
> **首次安装会改写机身固件，有无法开机、数据丢失及付费维修风险。** 加载器由社区提供，未经尼康认证。仅适用于已运行 **Nikon Z 6II C 1.70** 的机身。不能确认型号、版本、加载器来源或不能接受风险，请停在这里。先读[风险声明](README.md)和[故障记录](TESTING.md)。
>
> **已经装过相同加载器？** 跳过本页刷写步骤，直接看[更换卡载模块](GUIDE.md)。版本页只显示 C 1.70 不能证明已安装加载器，不要为试探而重复刷写。

## 先分清三个文件

| 文件名 | 来源 | 用在哪里 |
|---|---|---|
| `Z6_2_0170.bin` | [尼康原厂 C 1.70 下载页](https://downloadcenter.nikonimglib.com/zh-cn/download/fw/560.html) | 生成工具的输入。保存在电脑上，原样备份。 |
| **`Z6_2_0170_loader.bin`** | 用下方上游工具在电脑生成 | **仅首次安装**放卡根目录，通过机身固件升级菜单刷写。 |
| **`Z62APP.BIN`** | [Z6II-Plus 测试包](https://github.com/ypfxiyue/Z6II-Plus/releases/tag/t8-disp-pre.1)解压得到 | **加载器安装完成后**放卡根目录，正常开机加载。绝不能当作升级包。 |

本页按 [xioi 原作者安装教程](https://github.com/xioi/z6iifw_patch/tree/553e0c601c907302ef9938492df01014214d9257#安装教程) 整理。下述校验值来自[该版本生成工具](https://github.com/xioi/z6iifw_patch/blob/553e0c601c907302ef9938492df01014214d9257/tools/build_loader_firmware.py)。尼康下载页只提供原厂文件和官方更新说明，不为第三方加载器提供保证。

## 第一步　准备机身、卡和电脑

1. 在扳手图标的「设定菜单 → 固件版本」核对机身型号和 C 版本。如果不是 Z 6II C 1.70，请停止，不要据此教程跨版本刷写或强制降级。
2. 备份相机设置、整张卡和旧模块，确认电脑能读出备份。准备充满电的电池、读卡器和已在该相机格式化的备用卡。**格式化会清除卡上数据**，切勿拿未备份的卡试验。确认所用卡对应机身设置中的主插槽，建议只插这一张卡。
3. 从尼康页面获取原厂文件。另行下载[原作者工具 ZIP（固定版本）](https://github.com/xioi/z6iifw_patch/archive/553e0c601c907302ef9938492df01014214d9257.zip)，完整解压。进入能直接看到 `tools` 文件夹的目录，把原厂输入文件的**副本**放在这里。不要使用 Z6II-Plus 发布页自动生成的 Source code 压缩包，里面没有工具。
4. 电脑安装 [Python 3](https://www.python.org/downloads/)。在上述目录打开终端。Windows 可在资源管理器地址栏输入 `powershell` 后回车。以下命令在电脑上执行，不在相机或卡内执行。

## 第二步　生成并检查加载器

**Windows PowerShell**（若使用 `python` 命令，请先确认其版本为 Python 3，并用它替代 `py -3`）

```powershell
py -3 --version
Get-FileHash .\Z6_2_0170.bin -Algorithm SHA256
```

**macOS / Linux**

```sh
python3 --version
shasum -a 256 Z6_2_0170.bin
```

Linux 若没有 shasum，可使用 `sha256sum Z6_2_0170.bin`。先对照下表的**输入**行，完全一致再继续。大小写不影响比对。

| SHA-256 核对对象 | 应当得到的值 |
|---|---|
| 原厂输入 | `5a9640b4c07abe1ecbf5a52655cbec6b893bba045bb2a1a1d21055b9f8f9d06d` |
| 加载器输出 | `aa5e2e8599f9126e92476c64e7de7c966d662d101e7d9ab19a358d1bb19ceacf` |

**Windows PowerShell**

```powershell
py -3 .\tools\build_loader_firmware.py .\Z6_2_0170.bin --output .\release\Z6_2_0170_loader.bin
Get-FileHash .\release\Z6_2_0170_loader.bin -Algorithm SHA256
```

**macOS / Linux**

```sh
python3 tools/build_loader_firmware.py Z6_2_0170.bin --output release/Z6_2_0170_loader.bin
shasum -a 256 release/Z6_2_0170_loader.bin
```

Linux 也可用 `sha256sum release/Z6_2_0170_loader.bin`。逐位核对**输出**行。若命令报错、输出已存在、文件名不符或校验失败，请停止，重新核对工具版本与输入文件。不要跳过检查，也不要拿旧输出继续。校验一致仅说明文件与参考版本一致。

## 第三步　只在首次安装时刷写

1. 确认备份完成后，将生成的 **Z6_2_0170_loader.bin** 放在卡最外层，与 DCIM 同级。保留原文件名。此时卡上不要同时放置其他升级包或 Z62APP.BIN。
2. 安全弹出存储卡，断开机身 USB，关机状态下把卡装入主插槽，开启相机。
3. 进入 **设定菜单 → 固件版本 → 升级固件**，核对屏幕信息。仅在完全符合上游说明且接受风险时确认。没有升级选项、提示异常或不确定时停止。不要靠改名、换用其他机型文件或反复刷写来尝试。
4. 严格按机身提示等待完成。**更新期间不得关机、拔卡、取电池或中断供电。** 若更新异常，不要强行断电或继续盲刷，请联系专业维修人员。
5. 确认机身提示完成并按提示关机，待写卡结束，取出卡。在电脑上将卡根目录的加载器升级包移出，电脑上保留备份。**刷写加载器与加载模块是两个独立步骤。**

## 第四步　安装 Z6II-Plus

从[测试版发布页](https://github.com/ypfxiyue/Z6II-Plus/releases/tag/t8-disp-pre.1)下载指定 ZIP。按[卡载模块手册](GUIDE.md)校验、复制 Z62APP.BIN，再正常开机。此时**不要再次进入升级菜单**。在「设定」中找 DISP quick menu、Date folders、Motion photo 和 RAW video。首次先关闭额外写卡功能。

加载器驻留机身，启动时按上游顺序尝试 B 盘、A 盘中的同名模块。两张卡同时存在模块时可能加载旧版。未找到可用模块时通常继续原有启动流程。**取卡或移除模块不会卸载加载器，也不能保证修复启动故障。** 具体回退和故障处理见[手册末节](GUIDE.md)。
