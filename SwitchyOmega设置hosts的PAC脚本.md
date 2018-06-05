```
var hosts={
    'test.localtest.com':'xxx.xxx.xxx.xxx:81',
    'test2.localtest.vip':'xxx.xxx.xxx.xxx:80'
}
function FindProxyForURL(url, host) {
  for(k in hosts)
      if(localHostOrDomainIs(host,k))
          return 'PROXY ' + hosts[k]
  return "DIRECT";
}
```