# Hawi 工具包

把对应文件放到解压后的 `images/`：

```text
images/uefisecapp.img
images/android_esp.img
images/qmcs.img
```

不要求成套。存在的文件会处理，缺失的跳过。没有 android_esp 时，加载器依次回退查找 `abl.img`、`LinuxLoader.efi`。输入必须来自需要处理的同一设备和固件。

Windows 双击 `build.bat`；Linux 运行 `bash build.sh`；Android 用支持脚本的文件管理器运行 `build.sh`。

## 输出

| 文件 | 位置 |
| --- | --- |
| 修补后的 UefiSecApp | 工具包根目录 `uefisecapp.img` |
| 更新后的 qmcs 镜像 | 工具包根目录 `qmcs.img`，有对应输入时生成 |
| Android 加载器 | `efisp/boot.efi` |
| 原始加载器 | 根目录 `ABL_original.efi` |
| 修补日志 | 根目录 `patch_log.txt` |
| BDS 目录树 | `qmcs/EFI/Boot/bds.efi` |

重复运行更新结果，保留已有菜单设置。设备上的自动部署通过模块或应用完成，正常安装只更新已挂载 qmcs 中的文件。不要因为输出了 qmcs.img 就直接覆盖不匹配设备的整个分区。

## 参数模式

需要指定输入和新输出目录时，可以使用：

```sh
sh build.sh /path/to/uefisecapp.img /path/to/android_esp.img - /path/to/new-output
```

Windows 对应：

```bat
build.bat C:\images\uefisecapp.img C:\images\android_esp.img - C:\images\new-output
```

第三个参数可填 qmcs 镜像；填 `-` 只生成目录树。参数模式的输出目录必须不存在。常规使用直接往 `images/` 放文件即可。
