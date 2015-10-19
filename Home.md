Welcome to the Linux-QT-e wiki!
2015年10月19日
项目要求需要使用QT进行上位机界面的制作。现在开始记录过程。
要求是交叉编译环境，最终代码运行于嵌入式平台下面。
1、关于是使用Wince还是使用Linunx系统，最终选择了Linux，没有办法说好或者不好，觉得Linux应该会更方便一些。
2、使用虚拟机环境+ubuntu14 作为基础开发环境。 
注意的是选则与使用的编译器等要与操作系统兼容，最好是32位的操作系统。
建立共享文件夹：
使用VMWarastation建立一个共享文件夹，方便文件来回的存储；
安装VMwaratools， 这个必须安装，否则会出现共享文件夹不能使用。   可以下载 VMwareTools-9.6.2-1688356.tar.gz ，然后手动安装。
安装步骤可以参考 帮助文件。
1在主机上，从 Workstation 菜单栏中选择[虚拟机] > [安装 VMware Tools]。
如果安装了早期版本的 VMware Tools，则菜单项为[更新 VMware Tools]。
2在虚拟机中，以 root 身份登录客户机操作系统，然后打开终端窗口。
3运行不带参数的 mount 命令以确定 Linux 分发版本是否已自动挂载 VMware Tools 虚拟 CD-ROM 映像。
如果已挂载 CD-ROM 设备，则将列出 CD-ROM 设备及其挂载点，如下所示：
/dev/cdrom on /mnt/cdrom type iso9660 (ro,nosuid,nodev)
4如果未挂载 VMware Tools 虚拟 CD-ROM 映像，请挂载 CD-ROM 驱动器。
a如果挂载点目录尚不存在，请创建目录。
mkdir /mnt/cdrom
某些 Linux 分发版本使用不同的挂载点名称。例如，一些分发版本的挂载点是 /media/VMware Tools，而不是 /mnt/cdrom。修改命令以反映您的分发版本所使用的约定。
b挂载 CD-ROM 驱动器。
mount /dev/cdrom /mnt/cdrom
某些 Linux 版本使用不同的设备名称或采取不同的方式组织 /dev 目录。如果 CD-ROM 驱动器不是 /dev/cdrom，或者如果 CD-ROM 的挂载点不是 /mnt/cdrom，请修改命令以反映您的分发版本所使用的约定。
5转到工作目录，例如 /tmp。
cd /tmp
6在安装 VMware Tools 之前，删除任何先前的 vmware-tools-distrib 目录。
此目录的位置取决于先前执行安装时所指定的位置。通常情况下，此目录位于 /tmp/vmware-tools-distrib 中。
7列出挂载点目录的内容，并记下 VMware Tools tar 安装程序的文件名。
ls mount-point
8解压缩安装程序。
tar zxpf /mnt/cdrom/VMwareTools-x.x.x-yyyy.tar.gz
值 x.x.x 是产品版本号，yyyy 是产品发行版本的内部版本号。
如果尝试在 RPM 安装之上执行 tar 安装，或者在 tar 安装上执行 RPM 安装，安装程序将检测到先前的安装，并且必须转换安装程序数据库格式，而后才能继续。
9如有必要，请卸载 CD-ROM 映像。
umount /dev/cdrom 
如果 Linux 分发版本已自动挂载 CD-ROM，则不需要卸载映像。
10运行安装程序并配置 VMware Tools。
cd vmware-tools-distrib
./vmware-install.pl
通常情况下，运行完安装程序文件之后会运行 vmware-config-tools.pl 配置文件。
11如果默认值符合您的配置，则请按照提示接受默认值。
12按照脚本末尾的说明操作。 

设置可以使用root进行登录
sudo gedit /usr/share/lightdm/lightdm.conf.d/50-ubuntu.conf
greeter-show-manual-login=true
sudo passwd root
设置密码