# onboard_workflow

Zhanggroup计算小组初始配置工作流程

管理员：叶子豪 23110220097@m.fudan.edu.cn

# 基本配置

## gitlab

本组的GitLab系统是一个搭建在本地集群上的代码管理以及资源共享平台。

其中包括了组内常用资源及教程；公用代码；以及协作开发的代码（个人开发代码也欢迎上传以便于版本控制）。

由于其中包含了许多基础教程，建议先完成注册获取资源，以便开展后续工作。

### gitlab账号注册

在校园网/VPN环境下访问本组gitlab：`http://10.158.134.128:8090/users/sign_in`，并进行注册，而后联系管理员通过认证

认证通过后，即可查看组内Wiki获取各类教程。

## newconsole服务器账户建立（联系管理员操作）

### 基本账户建立以及文件夹权限设置

```bash
su root
useradd -m ${new_account} -G quantum
passwd ${new_account}
chown -R ${new_account}:quantum /home/${new_account}/
chmod -R a+rx /home/${new_account}/
```

### ypbind中增加用户

```bash
/usr/lib64/yp/ypinit -m
# 按照提示输入全部host名称
```
测试是否能够正常提交任务

### 调整用户可用资源量

```bash
qconf -mrqs
# 根据实际情况调整
```

**至此，新账户已经可以通过Xftp或putty等方式登录（ip 10.158.134.128）**

推荐的高级设置（尤其是涉及到代码开发的）请继续阅读后续内容。

# 高级配置

## VScode安装

VScode是一个被广泛应用的可视化编程软件，同时也可以连接服务器。

其可视化特性以及丰富的插件让它成为我们组推荐用于连接服务器工作的软件。

### 本地端（Windows or MacOS）安装

Onboarding成员前往vscode官网自行下载安装，务必注意为`1.81.0`版本
Windows x86用户可直接用此链接下载：`https://update.code.visualstudio.com/1.81.0/win32/stable`

其他操作系统用户请前往：`https://code.visualstudio.com/docs/supporting/faq#_previous-release-versions`
根据网页提示下载对应版本

提醒：安装完成后，务必将VScode自动更新功能禁用

本地端软件安装完成后，安装`Remote-SSH`，`Remote-SSH: Editing Configuration Files`，`Remote Explorer`插件

向`C:\User\{username}\.ssh\config`文件（若无请创建）中写入如下内容：
```
Host newconsole
    HostName 10.158.134.128
    User {new_account}
```
刷新REMOTES界面后出现`newconsole`，尝试在新窗口中连接  
应该会需要输入密码，而后卡在安装vscode-server界面，而后需要进行服务器端vscode-server离线安装

### 服务器端（Linux）server安装（本地安装完成后联系管理员操作）

参考`https://zhuanlan.zhihu.com/p/294933020`

获取`/home/${new_account}/.vscode-server/bin/`中的文件夹名（一串数字+字母），即为commit_id

而后本地下载commit_id对应的`vscode-server-linux-x64.tar.gz`并scp上传到服务器，在相应位置解压，并将`extensions`文件夹中内容复制到`bin`同级的`extensions`文件夹中

## gitlab

### 服务器gitlab环境配置

为了能够直接从服务器上从gitlab下载代码或向gitlab提交代码，我们需要在服务器上配置相关环境。

gitlab账号认证通过后，在服务器上运行以下命令创建sshkey：
```bash
ssh-keygen -o -t rsa -b 4096 -C "email@example.com"
```
其中`email@example.com`应替换成注册gitlab时的邮箱

而后将生成的sshkey上传到gitlab中，流程参考：
`https://zhuanlan.zhihu.com/p/312259632`

### 从gitlab上拉取提交/后处理高斯任务的代码库

在`/home/${new_account}`下运行：
```bash
git clone http://10.158.134.128:8090/zyyyzh/gjftools.git
```
在当前文件夹下应该会生成`gjftools`文件夹，进入其中并运行：
```bash
git switch develop
```
检查该文件夹中的文件及内容和`http://10.158.134.128:8090/zyyyzh/gjftools/-/tree/develop?ref_type=heads`中是否一致

此时python代码应尚不能运行，需使用miniconda创建虚拟环境

## miniconda（python环境）

python是在日常数据处理和机器学习中最为广泛应用的编程语言，而anaconda（miniconda）则是最常用的python环境管理软件。

我们强烈建议所有组员使用conda来管理python环境，并建议使用miniconda以节约服务器硬盘空间。

### miniconda下载及安装

从官网下载Linux x64版本miniconda安装脚本，置于`/home/${new_account}`下，
并运行：
```bash
bash Miniconda3-latest-Linux-x86_64.sh -b -p /home/${new_account}/miniconda/
```
根据提示完成安装

安装完成后，重启terminal或运行
```bash
source ~/.bashrc
```
在提示符前出现`(base)`即为安装成功

### 创建及使用conda虚拟环境

创建并启动conda虚拟环境：
```bash
conda create -n ${general} python=3.11 -y
conda activate ${general}
```
测试在terminal中使用：
```bash
cd gjftools
python
>>> from gjftools import gjfdata
```
测试在jupyter notebook中使用：  
打开`gjftools_tutorials.ipynb`，在右上角选择内核处选择`python environment-${general}`  
并运行前三个代码块
