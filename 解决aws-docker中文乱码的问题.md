```
添加环境变量：
key:LANG
value:C.UTF-8
```

MAC下Excel导入linux下csv文件中文乱码解决方案：
```
:setfileencoding vim查看文件编码，比如说utf8，然后：
iconv -f UTF8 -t GB18030 源文件.csv >新文件.csv
```