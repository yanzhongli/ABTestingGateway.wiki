
$ wget http://www.lua.org/ftp/lua-5.2.3.tar.gz
$ tar zxf lua-5.2.3.tar.gz
$ cd lua-5.2.3
$ make linux test


可能遇到问题：
lua.c:67:31: error: readline/readline.h: No such file or directory

安装readline-devel

centos ： 
yum install readline-devel
debian: 
apt-get install libreadline-dev
Mac OSX:
brew search lua
brew install lua