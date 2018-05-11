安装方法(限windows安装方法)：

1.安装 VirtualBox-5.2.8-121009-Win.exe。

2.安装 vagrant_2.0.3_x86_64.msi。(请升级到最新的)
升级地址：https://www.vagrantup.com/downloads.html

3.安装 Git-2.17.0-64-bit.exe。

4.在工作目录下面 git clone https://github.com/laravel/homestead.git

5.执行 bash init.sh

6.执行 ssh-keygen

7.执行 vagrant box add laravel/homestead

8.添加 ssh keys 到 

 ![](https://github.com/liugj/boqii/blob/master/%E7%AC%AC8%E6%AD%A5.png)

9.在工作硬盘新建ec文件夹，然后执行下面
git clone git@code.boqii.com:ec/shop.git

git clone git@code.boqii.com:ec/shopapi.git

git clone git@code.boqii.com:openapi/shop.git openapi/shop


10.安装
1) framework4_ttrar.exe
   2) Windows6.1-KB2506143-x64.msu
   3) 重启电脑

11.进入 homestead 例如：cd work/homestead/
启动vm

1) 对于单虚拟机
$ vagrant up

2) 如果同一个Vagrantfile定义了一个以上的虚拟机，则：
$ vagrant up [vm-name]
其他命令类似。如果省略vm-name，则依次启动所有vm。

3) 重启
$ vagrant reload [vm-name]

4) 关机
$ vagrant halt [vm-name]

5) 销毁虚拟机
$ vagrant destroy [vm-name]

6) ssh登录虚拟机
$ vagrant ssh [vm-name]

12.将文件 Homestead.yaml 覆盖到 
/e/work/homestead 中，修改 

 ![](https://github.com/liugj/boqii/blob/master/%E7%AC%AC12%E6%AD%A5.png)


13.修改本机 host文件，添加如下:
192.168.10.10   shoplocal.boqii.com 
192.168.10.10   openapi-shop-local.boqii.com
192.168.10.10  blocal.boqiicdn.com

14.在工作目录code下面 执行
git@code.boqii.com:community/static.git community/static

15.修改静态文件路径
/e/code/ec/shop
vi application/config/localhost/constants.php
 ![](https://github.com/liugj/boqii/blob/master/%E7%AC%AC15%E6%AD%A5.png)

16.刷新 http://shoplocal.boqii.com/  (Ci框架)
  ![](https://github.com/liugj/boqii/blob/master/%E7%AC%AC16%E6%AD%A5.png)
表示成功

17.查看商城接口是否正常(lumen框架5.4)
http://openapi-shop-local.boqii.com/
 
  ![](https://github.com/liugj/boqii/blob/master/%E7%AC%AC17%E6%AD%A5.png)

以上需要的相关软件，见百度云盘(永久有效)

链接：https://pan.baidu.com/s/1CshwjH-FaQOfV8Z258jniA 密码：xu44