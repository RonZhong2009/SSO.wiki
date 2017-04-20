## # Windows-----------------------------------------preflight

install XAMPP , it will install Apache and PHP automatically

## # Windows----------------------------------------apache
>httpd.conf
    `<VirtualHost *:80>
        ServerName ronidp_server
        #DocumentRoot C:\xampp\simplesamlphp-1.14.12\www

        Alias /simplesaml "C:\xampp\simplesamlphp-1.14.12\www"

	#Alias /simplesaml "C:/xampp/simplesamlphp/www"
	<Directory "C:\xampp\simplesamlphp-1.14.12\www">
        	AllowOverride AuthConfig
        	Require all granted
	</Directory>

    </VirtualHost>
`

>for ssl/certs/apache-selfsigned
>
`    openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt`
**httpd_ssl.conf**
please put this section at the top of the VirtualHost list, otherwise it may not override by other virtualhost.

`    
    <VirtualHost *:443>

    SSLCertificateKeyFile "C:\xampp\apache\conf\ssl.key\server.key"
    SSLCertificateFile "C:\xampp\apache\conf\ssl.crt\server.crt"

    <FilesMatch "\.(cgi|shtml|phtml|php)$">
	SSLOptions +StdEnvVars
    </FilesMatch>


    SSLEngine on
    SSLOptions +StrictRequire

    SSLProtocol -all +TLSv1 +SSLv3
    SSLCipherSuite HIGH:MEDIUM:!aNULL:+SHA1:+MD5:+HIGH:+MEDIUM

    SSLVerifyClient none
    SSLProxyEngine off

    <IfModule mime.c>
        AddType application/x-x509-ca-cert      .crt
        AddType application/x-pkcs7-crl         .crl
    </IfModule>


        ServerName ronidp_server
       
	Alias /simplesaml "C:/xampp/simplesamlphp-1.14.12/www"

	<Directory "C:\xampp\simplesamlphp-1.14.12\www">
		SSLOptions +StdEnvVars
		
		DirectoryIndex index.php index.html index.htm
		Options Indexes FollowSymLinks
        	AllowOverride None
        	Require all granted


        	<IfModule mod_suphp.c>
                	suPHP_Engine On
                	suPHP_UserGroup webapps webapps
                	SetEnv PHP_INI_SCAN_DIR
                 	SetEnv SIMPLESAMLPHP_CONFIG_DIR /var/simplesamlphp/config
        	</IfModule>

	</Directory>
    </VirtualHost>`

 
## Windows----------------------------------------simplesaml

config

* 1.metadata/saml20-idp-hosted: for configuring the current instance as an Idp, eg. URLs, the authentication Types(user/password list, SQL, LDAP.etc) and Formats of NameIDs
* 2.metadata/saml20-sp-remote: for populating in the metadata of the SP you want to register in Idp
* 3.config/config.conf: set the Idp or SP you want this instance to be, and give the name of cookies maybe
* 4.You need to enable authentication modules before you can use them*   touch modules/exampleauth/enable(on linux)--create an empty file named enable(on windows )
