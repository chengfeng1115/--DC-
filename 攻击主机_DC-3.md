# DC-3

## 先扫描：

```
nmap -sP 192.168.246.0/24
```

![image-20261124151733319](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124151733319.png)

IP：192.168.246.171

看服务：

```
nmap -p- -sV 192.168.246.171 

nmap -A -p- -v 192.168.246.171 
-A 综合性扫描
-v 冗余模式。强烈推荐使用这个选项，它会给出扫描过程中的详细信息
```

![image-20261124161810102](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124161810102.png)可以看到就开了个80端口，Web 服务为 Apache 2.4.18 (Ubuntu)，CMS 为 Joomla

```
.Nikto简介
Nikto是一个开源的WEB扫描评估软件，可以对Web服务器进行多项安全测试，能在230多种服务器上扫描出 2600多种有潜在危险的文件、CGI及其他问题。Nikto可以扫描指定主机的WEB类型、主机名、指定目录、特定CGI漏洞、返回主机允许的 http模式等。
2.Nikto扫描
  我们前面已经知道了CMS是joomla，并且知道了后台地址，针对于这一个靶场这一步没有任何意义，这里只是提供一个思路，目录扫描，这里就不拓展了。
```



## 访问80端口

数据库名

![image-20261124171641712](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124171641712.png)

表名

![image-20261124180330395](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124180330395.png)

列名：



![image-20261124175705717](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124175705717.png)

用户名和密码

![image-20261124180406036](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124180406036.png)

john解密

![image-20261124180702055](C:\Users\ASUS\AppData\Roaming\Typora\typora-user-images\image-20261124180702055.png)

admin/snoopy