# DW100Pro刷TWRP并安装Gapps
> 由于recovery无法正常刷入，以下无效

> 怀疑是签名原因，但是可以正常刷入boot，且原recovery也无法刷入，故排除签名原因。

> 最后采用下文的替代方法成功实现谷歌服务和商店
## 总结
装驱动 > 下载 dpd_dump > kick 进深刷 > 用 `r 分区名称` 命令导出 recovery 和 vbmeta > 使用重命名后缀为img的recovery进行TWRP制作 > 使用 SRPD AVBtool Sign Web 进行签名 > 写入后重启到recovery
## 步骤
1. [装驱动](https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/wiki/Unlock)
2. [下载 spd_dump](https://github.com/TomKing062/spreadtrum_flash)
3. 由于 DW100Pro 无法正常进入深刷，故采用 Kick 方式
4. 解压spd_dump，打开X86版本文件夹（X64版本无法正常热插拔进入Kick），CMD里输入 `spd_dump -kickto 2 --wait 300` 后将手表关机连接USB插上电脑
5. 显示FDL2，然后输入 `r 分区名称` 进行导出（vbmeta, boot, recovery)，在这里只需要 vbmeta 和 recovery，vbmeta用来签名，recovery用来制作twrp.img
6. 打开online twrp builder，选择刚才的recovery并重命名后缀为img，点开始构建，往下滑查看工作ID，输入工作ID查看构建是否完成，完成后点击下载即可（由于online twrp builder对IP质量有要求，故采用指纹浏览器来下载）
7. 尝试刷入recovery

![{92DAFB0D-8EB5-4667-B310-B76D5663E1A7}](https://github.com/user-attachments/assets/e47b651d-fcb3-40d6-9598-dfc2a4ba6c80)
![{511FF405-02CB-4494-9913-C90BAC790BD0}](https://github.com/user-attachments/assets/590c5a60-14a3-4488-be31-fd39d236e441)

## 另一种方式
1. 用microG代替原生谷歌服务，更省电和极致隐私性
2. 用Aurora Store代替原生谷歌商店用来下载软空间