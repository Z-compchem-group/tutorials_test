# 任务管理

本组计算队列使用SGE框架，不支持跨节点并行，暂无公用GPU资源。

登录服务器后，可首先在终端中输入以下命令查看队列信息：
```bash
qstat -f
```
输出表格从左至右依次为：
- 队列名称@节点名称 (all.q@g0401)
- 队列类型 (BIP)
- 节点CPU使用量/总量 (40/48) 均为物理核心
- 负载 (25.46)
- 架构 (lx24-amd64)
- 状态 (若不为空白即为节点出现异常，请尽快联系管理员排查)

## 任务提交

### 最简提交方式（其他提交方式见末尾）

使用**qg09**任务提交shell脚本：
```bash
qg09 -p 8 -f test.gjf
```
参数介绍：
- `-p (=4)`：任务使用核数（默认为4）
- `-f (str)`：任务输入文件（不同任务类型不同）
- `-a`：提交当前文件夹下所有未运行任务（无同前缀.o .po文件）输入文件，无需输入额外信息。使用示例：
```bash
qg09 -p 8 -a
```
- `-q (host)`：指定提交到某个节点或指定不提交到某个节点。使用示例：
```bash
qg09 -p 8 -f test.gjf -q g0401  # 指定提交到g0401节点
qg09 -p 8 -f test.gjf -q !g0401  # 指定不提交到g0401节点
```
指定任务类型参数：（默认为g09）
- `-x`：使用gaussian调用xtb（GFN2-XTB）进行计算
- `-c`：使用rpipfmin进行构象搜索
- `-t`：使用CREST进行构象搜索
- `-s`：进行sobEDA任务
- `-g`：使用g16进行计算
使用示例：
```bash
qg09 -p 1 -f testxtb.gjf -x
qg09 -p 8 -f testg16.gjf -g
```

## 查看任务情况

终端中输入：
```bash
qstat
```
若无任务则无返回信息

正常返回从左至右依次为：
- `jobid`：任务编码，与.o .po文件后缀以及输出文件夹命名相同
- `prior`：任务优先级，与核数有关
- `name`：任务名称，一般与输入文件前缀相同
- `user`：任务提交者，`qstat`默认只能看到自己提交的任务
- `state`：任务状态，`r`为正常运行，`qw`为排队中，`dr`为正在删除或机器死机未重启，`t`为正在上传，`Eqw`为提交有误。若某任务长期（>30min）处于非`r`或`qw`情况，请尝试删除后重新提交，或联系管理员检查。
- `submit/start at`：任务提交/开始运行时间
- `queue`：任务所在节点
- `slots`：任务使用核数

### fullqstat

由于qstat对于输出的任务名称长度有限制，不利于查看，因此建议将下列内容添加到`~/.bashrc`文件最后：
```
# enable qstat to display full job name
alias fullqstat="echo 'job-ID  prior    name' && yes '-' |sed '100q' |tr -d \
'\n' && echo && qstat -xml | tr '\n' ' ' | sed 's#<job_list[^>]*>#\n#g'  | sed \
's#<[^>]*>##g' | grep ' ' | column -t"
```
重新启动终端或运行`source ~/.bashrc`后即可使用
```
fullqstat
```
命令查看完整任务名称输出

## 中间文件获取

可以通过ssh方式登录到各计算节点：
```bash
ssh g0401
```
密码与newconsole相同

中间文件夹统一在`/tmp/{$username}/{$jobid}`路径下，如`/tmp/yzh/155803`

各计算节点的`/home`文件夹与newconsole共享，因此只需要使用`cp`命令将需要的文件复制到`/home/{$username}`下你需要的位置即可

### 自动化提取脚本autocollect

为了自动化的提取各台节点上的同类任务，建议使用autocollect脚本
`http://10.158.134.128:8090/zyyyzh/gjftools/-/blob/develop/othertools/autocollect.py`

将其复制到你个人文件夹下，并根据你的实际情况修改其中`configuration part`的各项内容

完成后`chmod +x autocollect`赋予可执行权限

并使用：
```bash
./autocollect
```
命令运行

运行时会提示：please input model jobname: ，此时输入你需要的任务名称的开头，即可忽略其他任务，如：
```
(base) [yzh@newconsole ~]$ ./autocollectg09
please input model jobname: ZCH
```
将会把你名下所有以ZCH开头的任务中间文件按要求进行提取

## 任务删除

使用qdel + jobid的命令
```bash
qdel 15005  # qdel jobid
```
若要批量删除一系列序号相连的命令：
```bash
qdel {15005..15010}  # 首尾均包含
```

## 进阶任务提交方式

使用**pyqsub**任务提交python脚本：  
（需安装好python环境）

鉴于python脚本的易用性和易扩展性，将qg09脚本的代码重构到python中，并进行了一定的升级

### 代码获取

`http://10.158.134.128:8090/zyyyzh/gjftools/-/blob/develop/othertools/qg09/pyqsub.py`

复制到服务器上个人文件夹下任意位置，运行：
```bash
python pyqsub.py -h
```
即可查看详细帮助文档（由于正在活跃开发中，暂不在此介绍）

### 建议运行方式

在个人的`~/.bashrc`文件末尾添加（具体路径根据实际情况调整）：
```bash
alias pyqsub="python /home/yzh/gjftools/othertools/qg09/pyqsub.py"
```
即可用`pyqsub`命令代替`python pyqsub.py`，使用更为便捷

## 本质任务提交方式

当需要提交全新类型任务时，应当撰写新任务脚本并使用此方法提交（或通过修改pyqsub提交）

本质上，队列任务提交使用如下命令（qg09和pyqsub都是基于此实现功能）：
```bash
qsub job_script
```
其中`job_script`为任务bash脚本，包含了任务中实际需要执行的bash命令以及一些基础环境设定，具体内容可参考：
```
http://10.158.134.128:8090/zyyyzh/gjftools/-/blob/develop/othertools/qg09/g09yzh01
http://10.158.134.128:8090/zyyyzh/gjftools/-/blob/develop/othertools/qg09/g09xtb01
http://10.158.134.128:8090/zyyyzh/gjftools/-/blob/develop/othertools/qg09/yzhcf801
```
或参考网上SGE队列提交脚本教程
