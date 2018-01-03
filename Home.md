安装BT面板

yum install -y wget && wget -O install.sh http://download.bt.cn/install/install.sh && sh install.sh

安装LAMP

选择Apache2.4 PHP7.2 MySQL5.5

下载网站代码

cd /www/wwwroot/
git clone https://github.com/Tai7sy/card-system.git
新建数据库

进入面板，数据库，新建
名称：卡
密码：pMepGetDBj 
新建完成后，导入数据库，选择card.sql

修改目录权限

cd card-system
chmod -R 777 storage/
chmod -R 777 bootstrap/cache/
修改配置文件

cp .env.example .env
进入面板，文件，网站目录，找到.env，进行编辑
此处请根据自身情况进行修改（演示用不到邮件）

APP_NAME="A Simple Card System"
APP_URL=http://card.evil5.com
APP_URL_API=http://card.evil5.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=card
DB_USERNAME=card
DB_PASSWORD=pMepGetDBj

#不使用邮件功能
MAIL_SEND=false
BT添加网站

域名card.evil5.com 
根目录/ www / wwwroot / card-system 
保存
点击刚才添加的网站 - 设置 - 网站目录
关闭“防跨站攻击”并修改运行目录为/ public重启php，网站正常访问