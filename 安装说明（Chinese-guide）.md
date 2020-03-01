EmuELEC 仅支持以下使用Amlogic芯片的设备： S905, S912, S905x2, S905x3, S922x, A311D.

初次安装步骤：
1. 下载设备型号对应的镜像，若无对应镜像可尝试通用（generic）版本
* EmuELEC-Amlogic.arm-x.x.x-generic.img.gz 用于 S905/S912 芯片
* EmuELEC-Amlogic-ng.arm-x.x.x-generic.img.gz 用于 S905x2,S905x3,S922x/A311D (注意文件名含ng)
2.准备高速存储卡，关系到游戏体验！存储卡读写速度影响EmuELEC加载和运行速度。
  使用Etcher 等同类工具如Win32DiskImager将镜像写入存储卡。
3.写入完成后，若你使用的是通用版本镜像，请确认使用的DTB文件与设备对应。可供替换的DTB文件存于存储卡根目录的device_trees文件夹。

**_请勿使用来自其他发行版的DTB文件！_**

DTB文件与对应设备平台的示例：
* Amlogic S905 = p200/p201
* Amlogic S905X = p212
* Amlogic S905D = p230/231
* Amlogic S905W = p281
* Amlogic S912 = q200/q201
备注：关于设备的dtb型号，可在安卓系统中使用终端命令`cat /proc/device-tree/amlogic-dt-id`查看，查询结果可提供完整的参考信息供你选择正确的DTB文件。

将你设备对应的DTB文件复制到存储卡根目录并重命名为dtb.img。
4.将存储卡插入设备。部分设备在首次运行EmuELEC时需在通电启动时长按“重置键”（有可能此键被隐藏需要借助牙签等工具）。
5.等待设备分区扩容完成，若无故障设备将自动重启，接着出现配置游戏手柄的提示。
备注：有时初次启动的分区扩容阶段的文件准备将非常缓慢，这取决于很多可能不被注意的因素。
