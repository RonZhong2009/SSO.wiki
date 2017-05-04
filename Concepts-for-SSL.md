
* > 1、证书=公钥+主题（Subject，公钥的归属主）+CA信息（Issuer，有CA的信息）+CA的签名+扩展信息。
* > 证书里不会有私钥。
* > 2、CA 是证书颁发机构，生成、签名、吊销证书的机构。比如 GeoTrust、VeriSign 这样的机构。想要获得 CA 颁发的证书，需要先准备好证书请求（Cert Request，里面包含自己的公钥、主题、一些说明证书用途的字段），发给 CA，CA 把 Cert Request 里面的信息填到证书里，把 CA 自己的信息也填到颁发者里，然后用自己严格保密的私钥对证书进行签名，发回申请者。
* > 3、CA 也分等级，最高一等叫根 CA，是由大众无条件信任的机构，根 CA 可以授权下级的中间 CA 给用户颁发证书。一个证书的信任链如下：（箭头表示信任）
* > 大众 --> 根 CA --> 中间 CA --> 中间 CA --> ... --> 中间 CA --> 证书
* > 4、X.509 是证书的保存格式的一种规定（Schema），规定证书文件里面要保存哪些数据。
* > 5、上面描述的从根 CA 开始证书颁发、管理、吊销机制称为 PKI 体系。
* > 6、都是 X.509 证书的具体保存方式的实现。比如有的是二进制方式存储，有的是 Base64 编码后存储。
* > .pem – (Privacy-enhanced Electronic Mail) Base64 encoded DER certificate, enclosed between "-----BEGIN CERTIFICATE-----" and "-----END CERTIFICATE-----"
* > .cer, .crt, .der – usually in binary DER form, but Base64-encoded certificates are common too (see .pem above)
* > .p7b, .p7c – PKCS#7 SignedData structure without data, just certificate(s) or CRL(s)
* > .p12 – PKCS#12, may contain certificate(s) (public) and private keys (password protected)
* > .pfx – PFX, predecessor of PKCS#12 (usually contains data in PKCS#12 format, e.g., with PFX files generated in IIS)
* > 7、证书有颁发，也有吊销机制。每个 CA 都维护着一个证书吊销列表（CRL），里面存着还没到期但是由于种种原因被吊销的证书信息。每台设备（PC/手机等）都像 RSS 订阅那样，定时从服务器上取一份回来缓存起来。当发现证书虽然在有效期但是列入 CRL 时，不再信任证书。除了缓存 CRL，还有一种可以实时向服务器发起请求要求验证某证书是否有效的方法，叫做 OCSP。
* > 所以当企业帐号被封之后，证书被吊销，iOS 客户端通过 CRL 或 OCSP 得知这一信息。但这里到底是 CRL 还是 OCSP，我还不太清楚。



> 生成的证书是肯定有私钥的，这个私钥如果不被要求导出，就会放到证书容器中，如果指定导出，就会生成 pfx 证书。.cer证书格式 不会保存私钥。


> 数字证书的持有人都有一对公钥和私钥，公钥是公开的，而私钥是由证书持有人在自己本地生成并持有，并且必须妥善保管和注意保密。

> 1）为私钥设置密码

> 产生私钥时，即下载数字证书时，浏览器会提示证书申请人设置私钥密码，通过这个密码来保护私钥免被非法使用。具体的设置方式：

> 点击下载CA证书，弹出如下提示框

> 点击"设置安全级别"

> 选择高级别，然后下一步

> 输入私钥密码即可。

> 2）私钥丢失或者忘记密码的处理

> ***

> 私钥密码一旦设定不可修改，如果忘记或者丢失密码，或者丢失计算机，只能通过向数字证书颁发机构重新申请证书，并作废之前的证书。

> some information could be got here https://github.com/chixq/chixq.com/wiki/SSL-and-CA

> ***

> ***
`
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<title>SSL</title>
<style type="text/css">
    li { list-style: none;  margin: 0; }
    p { margin: 0; }

    span.l { color: red; font-weight: bold; }

    a.mapnode:link {text-decoration: none; color: black; }
    a.mapnode:visited {text-decoration: none; color: black; }
    a.mapnode:active {text-decoration: none; color: black; }
    a.mapnode:hover {text-decoration: none; color: black; background: #eeeee0; }

</style>
<!-- ^ Position is not set to relative / absolute here because of Mozilla -->
</head>
<body>
<p>SSL
<ul><li>content of CA certificate
<ul><li>Version 

</li>
<li>Serial Number

</li>
<li>Algorithm ID 

</li>
<li>Issuer 

</li>
<li>Validity 

</li>
<li>Not Before

</li>
<li>Not After

</li>
<li>Subject

</li>
<li>Subject Public Key Info

</li>
<li>Public Key Algorithm

</li>
<li>Subject Public Key

</li>
<li>Issuer Unique Identifier (Optional) 

</li>
<li>Subject Unique Identifier (Optional)

</li>
<li>Extensions (Optional) 

</li>
<li>Certificate Signature Algorithm 

</li>
<li>Certificate Signature 

</li>

</ul>
</li>
<li>digital signature scheme
<ul><li>&nbsp;
<ul><li>reasons
<ul><li>Authentication(for sender's ID)

</li>
<li>Integrity(for msg)

</li>
<li>Non-repudiation(for verifying sender's action)

</li>

</ul>
</li>
<li>contains
<ul><li>A key generation algorithm
<ul><li><p>selects a private key uniformly at random from a set of possible private keys--&gt; the private key and a corresponding public key.
</li>
</ul>
</li>
<li>A signing algorithm
<ul><li> given a message and a private key, produces a signature.

</li>

</ul>
</li>
<li>A signature verifying algorithm 
<ul><li><p>given the message, public key and signature, either accepts or rejects the message's claim to authenticity.
</li>
</ul>
</li>

</ul>
</li>

</ul>
</li>

</ul>
</li>
<li>Update the status of CA certifiate
<ul><li>CRL: retrieve the copy from the CA between a regular time, then update the CERs with the new copy

</li>
<li>OCSP: query the status of CA certificate instantly

</li>

</ul>
</li>
<li>request for a CA certificate
<ul><li>step1. make a CSR(Certificate Signing Request) file , by the applicant
<ul><li>Outputs(during the processing)
<ul><li>public key: &nbsp;is just the CSR file

</li>
<li>private key: stored on the server

</li>

</ul>
</li>
<li>How
<ul><li>Apache: 
<ul><li>use OpenSSL command lines --&gt; Key and CSR

</li>

</ul>
</li>
<li>Tomcat,JBoss, Resin:
<ul><li>use Keytool &nbsp;--&gt; JKS and CSR

</li>

</ul>
</li>
<li>IIS:
<ul><li>use wizard to create--&gt; a request and CSR file

</li>

</ul>
</li>

</ul>
</li>

</ul>
</li>
<li>step2. CA authentication
<ul><li><p>1. (DV)ceritificat. &nbsp;domain verification, with administrator mailbox to authenticate
<ul><li>adv: fast

</li>
<li>disadv: no enterprise name in signed certificate

</li>

</ul><p>2.(OV) certificate. organization (enterprise) doc verification, with the license of enterprise, need 3 to 5 days
<p>3.(EV) certificate, enhancement? need both two ways above, it's more strict
</li>
</ul>
</li>
<li>step3. certificate installation(on Server)
<ul><li>How
<ul><li>Apache
<ul><li>1.copy Key and Cer to file directly

</li>
<li>2.update the httpd.conf file

</li>

</ul>
</li>
<li>Tomcat.ect
<ul><li>1.import the .Cer file into .jks file

</li>
<li>2.copy .jks to server

</li>
<li>3.update server.xml (or assigned it in code)

</li>

</ul>
</li>
<li>IIS
<ul><li>1.handle the suspend reuqest

</li>
<li>2.import .cer file

</li>

</ul>
</li>

</ul>
</li>

</ul>
</li>

</ul>
</li>
<li>SSO related
<ul><li><p>Temporary certificates and single sign-on. This approach involves a server that acts as an offline certificate authority within a single sign-on system. A single sign-on server will issue digital certificates into the client system, but never stores them. Users can execute programs, etc. with the temporary certificate. It is common to find this solution variety with X.509-based certificates.
</li>
</ul>
</li>
<li>file types in SSL certificate
<ul><li><p>.pem &#8211;&nbsp;(Privacy-enhanced Electronic Mail) Base64 encoded DER certificate, enclosed between "-----BEGIN CERTIFICATE-----" and "-----END CERTIFICATE-----"
<p>.cer, .crt, .der: &nbsp;usually in binary DER form, but Base64-encoded certificates are common too (see .pem above)
<p>.p7b, .p7c &#8211;&nbsp;PKCS#7 SignedData structure without data, just certificate(s) or CRL(s)
<p>.p12 &#8211;&nbsp;PKCS#12, may contain certificate(s) (public) and private keys (password protected)
<p>.pfx &#8211;&nbsp;PFX, predecessor of PKCS#12 (usually contains data in PKCS#12 format, e.g., with PFX files generated in IIS)
</li>
</ul>
</li>

</ul></body>
</html>
`