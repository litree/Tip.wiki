Welcome to the Tip wiki!

### python pip创建本地源
1. pip install -d dir onemodel 将下载的包以.whl格式放入dir路径
2. pip install --no-index --find-links=dir onemodel 从本地路径中下载

### python sys.path.append导入包路径

### 配置hdfs hadoop2.7为例
1. 下载并解压hadoop2.7tar包,进入目录
2. 配置etc/hadoop/{core-site.xml,hdfs-site.xml,mared-site.xml} 方法见http://jingyan.baidu.com/article/f00622283a76c0fbd3f0c839.html
3. 在etc/hadoop/slave文件上写上datanode节点的主机号或ip
4. etc/hadoop/hadoop-env.sh 配上JAVA_HOME
5. （多节点需要）将hadoop目录分发到从节点上
5. 主节点bin/hadoop namenode -format格式化
6. 主节点bin/start-dfs.sh 启动hdfs

# hdfs namenode 内存管理   
http://blog.csdn.net/guohecang/article/details/52356748#t3
# hdfs 合并fsimage和edits  
http://blog.csdn.net/yanshu2012/article/details/54669751

### useradd命令详解http://blog.csdn.net/davil_dev/article/details/6942128

### ssh免密码登录简便方法
http://blog.csdn.net/zzu09huixu/article/details/36416007

### spark配置文件
1. conf/slaves
2. conf/spark-env.sh
http://database.51cto.com/art/201404/435674.htm

### spark 调优   
包括 代码层、资源层、数据倾斜、shuffle等
http://blog.csdn.net/u012102306/article/details/51556450

### hbase原理
http://blog.csdn.net/u010270403/article/details/51648462

### dremel 原理
http://www.360doc.com/content/12/0824/15/11586_232093513.shtml

### redis安装
1. 解压安装包
2. cd redis-...
3. make && make install
4. vim redis.conf 修改daemonize yes
5. redis-server redis.conf启动

### centos7 配置nginx npm包安装
http://jingyan.baidu.com/article/aa6a2c14dc36640d4d19c47e.html


### mysql创建用户，配置权限等
1. 创建用户
```create user ly identified by '123456';    
2. 授予权限
```GRANT privileges ON databasename.tablename TO 'username'@'host'```   
privileges - 用户的操作权限,如SELECT , INSERT , UPDATE 等.如果要授予所的权限则使用 ALL   
用以上命令授权的用户不能给其它用户授权,如果想让该用户可以授权,用以下命令:
```GRANT privileges ON databasename.tablename TO 'username'@'host' WITH GRANT OPTION;
flush privileges;```
http://www.111cn.net/database/mysql/46288.htm    
3. mysql 自动选择插入还是更新    
```insert into report1 values('124','zhongguo','1.0','relayTime',34,1,15) ON DUPLICATE KEY UPDATE indicator='testTime',indicatorMaxValue=100,indicatorMinValue=0,indicatorAvgValue=50;```
http://blog.chinaunix.net/uid-9950859-id-99088.html

### 命令行ctrl＋快捷键    
Ctrl+c 结束正在运行的程序

Ctrl+d 结束输入或退出shell

Ctrl+s 暂停屏幕输出【锁住终端】

Ctrl+q 恢复屏幕输出【解锁终端】

Ctrl+l 清屏，【是字母L的小写】等同于Clear

Ctrl+a 切换到命令行开始

Ctrl+e 切换到命令行末尾

Ctrl+u 清除剪切光标之前的内容

Ctrl+k 清除剪切光标及光标之后的内容
Ctrl+y 在光标处粘贴剪切的内容
Ctrl+r 查找历史命令【输入关键字，就能调出以前执行过的命令】
Ctrl+t 调换光标所在处与其之前字符位置，并把光标移到下个字符
Ctrl+x+u 撤销操作

Ctrl+z 转入后台运行【用户退出时，停止。请参阅曾写blog：linux ctrl+Z的作用  】