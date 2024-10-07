# TIM搭建教程
***
## 环境要求
1. NGINX版本自定义。
2. PHP / MYSQL 8.0 (编译效果更佳)。
3. PHP扩展 FILEINFO OPCACHE SG11。
4. 程序根目录的lilith_com.sql文件上传到/www/backup/database
5. 程序根目录的ixed.lin文件替换到/www/server/php/80/lib/php/extensions/no-debug-non-zts-20200930 然后重启PHP环境
6. BT尽量装DEBIAN,CENTOS已经停止维护。
7. 不要问我BT怎么装,我也不会。

***
# 搭建步骤
***
### 1.程序包,SHELL脚本包的上传位置
![image](https://github.com/user-attachments/assets/50830ad0-3603-4991-a2d7-d1410fb67b42)
> demo下面就是整个程序包, script下面就是整个shell脚本包。
***
### 2.注意事项
1. 脚本包的config.sh里面的root_mysql_password参数为当前服务器的数据库密码。
2. 不知道数据库密码在哪里的,自行百度,因为我也不知道。
3. shell分为手动和自动化两个手法,喜欢什么就用什么,别问我什么好,我没用过。
4. 自动化有baidu.sh,biying.sh,baidu = 百度 biying = 必应,关于这两个脚本的优化区别别问我为什么,不是我写的。
5. 回到demo程序包,content为素材包,素材包问题自己解决,不要来问我有没有,因为我没有。
6. > 关于TDK的格式,有两种方法,文件位置在 content/tdk.txt
    * shell手动案例为 ：顶级域名||标题||关键词1,关键词2,关键词3,关键词4||描述||数据库名||数据库密码||备案号||logo标题
    * shell全自动案例为 ：顶级域名||标题||关键词1,关键词2,关键词3,关键词4||描述||||||备案号||logo标题
    * 上面两个案例需要注意的是,关键词必须满足4个以上,英文逗号隔开,别问我为什么4个以上这种问题,备案号可为空。
***
### 3.批量建站
![image](https://github.com/user-attachments/assets/e42ee725-8383-41ae-99a1-c22fc47b638e)
   * 关于批量建站的格式,有两种方法
***
### 4.shell脚本的使用
* 需要用到什么脚本,就上SSH终端运行即可。
* 如果存在提示没权限,给script文件夹755。
* DEMO: 比如我现在要做必应, 直接SSH终端运行 /www/script/biying.sh
***
### 5.shell脚本报错归档
* 大部分都是做了错误输出的。
* 关于SSL失败的原因有：
    * 域名解析IP的错误
    * 解析了,但是还没有通
    * 域名存在大写
    * 证书API限速 limit字眼
    * 申请证书超时 time out字眼
    * config.sh参数 root_mysql_password 没有改成当前服务器的数据库root密码
* 证书的位置有2个:
      * /root/.acme.sh
      * /www/server/panel/vhost/cert
***
### 6.使用GET脚本来批量跑API接口
* GET/config.json TOKEN参数为你程序里面的TOKEN值
* 经过shell脚本执行完毕的域名,放到domain.txt 里面,需要带上HTTP协议
* 加了301重定向的必须要加301重定向,默认加www吧
* 接口为 update.php sql.php delete.php 顺序不能乱,别瞎搞
* 当跑完上面前两个的时候,暂时不要跑delete.php
* 先去批量获取一下首页的TITLE查看是否正确,确认无误后继续跑delete.php