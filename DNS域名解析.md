DNSPod是国内的DNS服务商，使用起来更方便，因而将域名的DNS服务商改为DNSPod。具体修改方式如下：

1. 登陆GoDaddy，将DNS服务器修改为DNSPod提供的服务器地址:

   ```
   f1g1ns1.dnspod.net
   f1g1ns2.dnspod.net
   ```

2. 登陆DNSPod，设置一个指向GitHub的A记录
 
   ```
   @   A   192.30.252.153
   ```

3. 在 [gmt-china.github.io](http://gmt-china.github.io) 中新建CNAME文件，其内容为 `gmt-china.org`
