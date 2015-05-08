## oVirt-ISO-ALL-In-One 镜像文件制作流程

### 环境准备

* 服务器1台

  * 内存大于等于8G
  * 磁盘大于等于500G
  * 可连接互联网

* CentOS7系统镜像

### 搭建制作环境

* 服务器安装CentOS7系统

* 配置网络（DNS解析）

* 配置YUM源（CentOS7+EPEL7+oVirt3.5）

  * EPEL源

    ```
    # yum -y install https://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
    ```

  * oVirt源

    ```
    # yum -y install http://resources.ovirt.org/pub/yum-repo/ovirt-release35.rpm
    ```

   > ######注意
   > 此处也可使用项目中提供的YUM源配置文件

* 安装工具包

 ```
 # yum -y install net-tools yum-utils vim git perl-XML-Simple createrepo lorax tree
 ```
> ######注意
> 确认lorax版本大于等于**19.6.51-1**

* 修改SELinux模式

 ```
 # setenforce 0
 # sed -i "s/^SELINUX.*/SELINUX=permissive/g" /etc/sysconfig/selinux
 ```

* 创建工作目录

 ```
 # mkdir /ovirt
 ```

* Clone github项目到本地

 ```
 # cd /ovirt
 # git clone https://github.com/OCselected/ovirt-iso-build.git
 ```

### 制作ISO

* 准备RPM包目录

 ```
 # mkdir -p /ovirt/iso_dir/Packages
 ```

* 下载RPM包
 
 ```
 # mv /var/lib/rpm{,.bak}
 # perl /ovirt/ovirt-iso-build/get_packages_list.pl /ovirt/ovirt-iso-build/ovirt-comps.xml | xargs  yumdownloader --resolve --destdir=/ovirt/iso_dir/Packages/
 # rm -rf /var/lib/rpm
 # mv /var/lib/rpm{.bak,}
 ```
 > ######注意
 > * 此处如果YUM源不可用，可使用项目中提供的YUM源配置文件（yum.repos.d）
 > * RPM包下载完成后需要确认下ovirt-comps.xml中ovirt相关包是否全部下载完成

* 制作RPM包仓库

 ```
 # createrepo -g /ovirt/ovirt-iso-build/ovirt-comps.xml /ovirt/iso_dir
 ```

* 生成ISO目录其它文件

 ```
 # cd /ovirt/ovirt-iso-build/
 # ./buildinstall.sh
 ```

* 拷贝RPM包仓库到ISO目录

 ```
 # cp -r /ovirt/iso_dir/* /ovirt/oVirt-iso
 ```

* 拷贝ks目录及isolinux.cfg文件到ISO目录

 ```
 # cp -r /ovirt/ovirt-iso-build/ks /ovirt/oVirt-iso
 # cp -f /ovirt/ovirt-iso-build/isolinux.cfg /ovirt/oVirt-iso/isolinux/
 ```

* 检查目录结构

 ```
# tree -a -L 1 /ovirt/oVirt-iso
/ovirt/oVirt-iso
├── .discinfo
├── EFI
├── images
├── isolinux
├── ks
├── LiveOS
├── Packages
├── repodata
└── .treeinfo

7 directories, 2 files
```

* 制作ISO
 
 ```
 # cd /ovirt/ovirt-iso-build
 # ./mkisofs.sh
 ```

### 定制化

* 增加RPM包

```
# vim ovirt-comps.xml
<packagelist>
   ...
   <packagereq type="mandatory">增加的软件包名</packagereq>
</packagelist>
```
> ######注意
> 增加RPM包时要确保该软件包存放到iso_dir/Packages目录中