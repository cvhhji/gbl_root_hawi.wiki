# 安装 Hawi

需要 root、兼容的本机 UefiSecApp 与 android_esp，以及正常挂载的 qmcs、persist。按 `SM8950`、`SM8975` 识别平台，机型名只作信息显示。

## 用应用安装

安装 [EFI Manager](https://github.com/cvhhji/gbl_root_manager/releases/latest)，授予 root，确认平台为 Hawi。进入管理页的“安装”，读取本槽 android_esp。应用修补本槽 UefiSecApp，把 BDS 写入 `qmcs/EFI/Boot/bds.efi`，并在 `persist/efisp` 部署 Android 加载器和工具。

Hawi 不需要旧 ABL，也不会把本槽 UefiSecApp 复制到另一槽。不需要照搬 Canoe 的 ABL 降级和首次格式化 Data 提示。

## 用模块安装

在 KernelSU、Magisk 或 APatch 中安装 `magisk_module.zip`，按音量键选择：

1. 语言。音量上为中文，音量下为英文；超时保留已有语言。
2. 是否修补 first-stage（init_boot）。
3. 是否修补 vendor_boot，仅限一加。
4. 是否首次部署。

首次部署处理当前槽自己的 UefiSecApp、android_esp 和共享启动文件。选择“否”只安装更新管理模块，保留现有启动文件。

qmcs 通过已挂载文件系统更新，写入前检查几何和分区大小，不覆盖原有 demura 等文件。`persist/efisp/settings.fat` 已存在时会检查并保留，不重新格式化。

## 可选修补

first-stage 修补 Android 首次挂载阶段的校验，支持官方 `init` 和 root 保存的 `init.real`，保留其余 ramdisk。vendor_boot 用于处理 `oplus_secure_guard_new`，仅限一加设备。小米等其他品牌不要选择 vendor_boot。

安装器会显示加载器修补的具体错误。一加专用警告特征不是其他品牌的必需项，但通用特征、分区和输入完整性仍需检查。

## 完成后

查看日志，再重启确认 Android 和 root。更新不同内容的 `boot.efi` 时，旧加载器保留为 `boot_backup.efi`，可以通过菜单中的 Android backup 回退。它不是分区镜像备份。

模块不保存分区镜像备份，不维护 OTA 重复处理标记，不需要 Fastboot 配对和额外驻留 EFI 驱动。卸载只移除管理程序，已部署的启动内容仍保留。
