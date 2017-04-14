There is an article on the internet as follows , which I refered to  http://www.cnblogs.com/276815076/archive/2013/03/15/2961742.html, after corrected some mistakes and added some comments.

# linux下安装apache及php


httpd-2.2.6.tar.gz安装指南  

1.解压缩

下载地址：http://www.filewatcher.com/m/httpd-2.2.6.tar.gz.6028951-0.html
```
# cd 下载文件所在目录
# tar -zvxf httpd-2.2.6.tar.gz
# cd httpd-2.2.6
```
2.创建安装目录
```
# mkdir -p /usr/local/apache2
# ./configure --prefix=/usr/local/apache2 --enable-modules=so --enable-rewrite
# make
# make install
```
3.启动和关闭apache
```
修改/usr/local/apache2/conf/httpd.conf文件（非必须），

将#ServerName www.example.com:80修改为ServerName 127.0.0.1:80(localhost:80)

# /usr/local/apache2/bin/apachectl -k start // 启动 apahce
用浏览器查看 http://localhost, 得到 it works ，说明 apache 已经配置成功了 .
# /usr/local/apache2/bin/apachectl -k stop // 停止 apache
```
php安装指南  

1.解压缩

下载地址：http://www.php.net
```
# cd 文件所在目录
# tar -zvxf php-5.5.0alpha6.tar.gz
# cd php-5.5.0alpha6
```
2.创建安装目录
```
# mkdir -p /usr/local/php
# ./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs
# make
# make install
```
3.复制php.ini

因为一般安装后的php目录$php/lib下没有php的配置文件，需要把解压目录下的php.ini-recommended复制到php的lib目录
```
#cp php.ini-recommended /usr/local/php/lib/php.ini
```
4.修改apache的配置文件httpd.conf

增加以下内容
```
LoadModule php5_module   modules/libphp5.so#安装php时候已经自动生成

AddType application/x-httpd-php php
```
5.测试

编写一个php文件，如a.php

<?php

phpinfo();

?>

放到apache的htdocs目录下，重启apache,在浏览器打开http://127.0.0.1/a.php

```
============================================
 I have installed php-5.6.30 and httpd-2.2.32, with those versions I encountered this build issues:
1.
/work/webtools/php-5.6.30/ext/iconv/iconv.c:1003: undefined reference to `libiconv_open'
/work/webtools/php-5.6.30/ext/iconv/iconv.c:1031: undefined reference to `libiconv'
/work/webtools/php-5.6.30/ext/iconv/iconv.c:1145: undefined reference to `libiconv_close'
collect2: error: ld returned 1 exit status
make: *** [sapi/cli/php] Error 1
[root@osboxes php-5.6.30]# cd ..

There are several solutions on the internet:
***************first one:
在安裝 PHP 到系统中时要是发生「undefined reference to libiconv_open'」之类的错误信息，那表示在「./configure 」沒抓好一些环境变数值。错误发生点在建立「-o sapi/cli/php」是出错，没給到要 link 的 iconv 函式库参数。 解决方法：编辑Makefile 大约77 行左右的地方: EXTRA_LIBS = ..... -lcrypt 在最后加上 -liconv，例如: EXTRA_LIBS = ..... -lcrypt -liconv 然后重新再次 make 即可。
 
或者用另一种办法
 
***************second one:
 
ln -s /usr/local/lib/libiconv.so.2 /usr/lib64/
 
再执行Make
 
make ZEND_EXTRA_LIBS='-liconv'

I recommend you use the first one, otherwise you still need to export environment variables with the second one. Yes, I did hit that problem. It's very annoying. 

============================================
2. 
Fatal error: Call to undefined function openssl_random_pseudo_bytes() in /var/simplesamlphp/lib/SimpleSAML/SessionHandlerPHP.php on line 169
***************solution: reinstall the php with openssl
./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs --with-openssl
update to :
./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs --with-openssl --with-libzip --enable-zip
otherwise, it may get error:
Fatal error: Call to undefined function gzinflate() in /var/simplesamlphp/vendor/simplesamlphp/saml2/src/SAML2/HTTPRedirect.php on line 113

============================================
3.
could not load libphp5.so and the apache could not parse the php file to render the page.
Just show the code in it directly.

***************solution: install the apache first, and assign its path in the configure arguments of php for installing it
just like the instructions in the previous section.

```
