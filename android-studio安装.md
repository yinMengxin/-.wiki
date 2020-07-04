重新安装Android studio出现一些问题：
# 1、SDK找不到
##自己下一个sdk到指定的目录下（我随便下的）中文网站http://tools.android-studio.org/index.php/sdk
##运行里面的sdkManager.exe,别管版本，先运行起来再说
##打开androidstudio--指定sdk路径
##setting - Appearance&behavior -- system setting --android SDK --里面的版本随便下
`注意打开 SDK Update Sites 左下角 Force****  前面的对勾！！就可以看到很多版本`

#  2、AndroidStudio 连不上dl.google.com的问题

比如部分 could not get resource...问题
## 原因：
连接不上dl.google.com，是因为DNS未解析出地址或者解析出的地址不对，导致访问超时。

## 解决方法
解决方法一：
使用干净的DNS服务器，如自己在远端搭建一个干净的DNS中继。
可以通过修改hosts文件，使用as内置sdk管理器在线下载

**解决方法二：** （有效）
找一个可用的ip，在hosts文件中手动添加一行索引。原理是直接提供域名查询结果，从而绕开DNS。

步骤如下：

查询可用Ip ---> https://www.ip138.com iP或域名查询中填写 dl.google.com ，可得到 ip地址列表

在控制台ping一下 ，看下结果是否正常 命令行输入 ping ip地址

在hosts文件中手动添加记录 hosts文件位置：C:\Windows\System32\drivers\etc
`这里可能会出现无法修改host的问题，右键-属性-安全-找到用户--勾选写入--确定`
hosts在文件的最后位置添加 ：
xxx.xxx.xx.xx dl.google.com

