# Hawi OTA 更新

系统安装完 OTA、重启前，修补另一槽自己的 UefiSecApp，并从目标槽 android_esp 更新 Android 加载器。当前 A 时目标 B，当前 B 时目标 A。

## 模块 WebUI

打开 BL Flasher，保持“更新 qmcs”开启，选择所需 first-stage、vendor_boot，再执行另一槽位刷写。程序读取目标槽自身固件，BDS 写入 qmcs 目录，启动文件放入 persist/efisp。

Hawi 不降级 ABL，也不从当前槽复制 UefiSecApp。不要使用 Canoe 的跨槽 ABL 保留步骤。

## EFI Manager

在管理页的“OTA 后操作”中查看目标槽和附加修补，确认处理清单后执行。Hawi 的应用和模块均可重新执行，不受之前的处理记录限制；写入后会读回校验。

## 只更新菜单

“更新 BDS 和启动工具”保留 Android 加载器和已有菜单设置。OTA 跨版本时还需要目标固件对应的 boot.efi，不能只更新 BDS。关闭“更新 qmcs”则只处理目标入口和选择的分区项，不完整刷新共享启动文件。

所有可选分区都使用目标槽自身镜像。未发生 OTA 时，不需要为了测试把其他版本镜像刷到备用槽。
