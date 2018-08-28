```
~/.ssh下config配置:
Host ip1 ip2
   IdentityFile ~/.ssh/xxx.pem

然后运行：
docker run -d -v /Users/xxxx/.ssh/:/root/.ssh -p 3306:3306 kingsquare/tunnel *:3306:服务ip:3306 ubuntu@跳转ip

```