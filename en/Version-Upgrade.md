[English](Home.md) | [中文](../zh-CN/版本升级.md) | [Back to Directory](Home.md)

---

### Check Current Version
```shell
./gocron -v

gocron version 1.0
```

### Version Requirements
Version upgrade is supported from v1.2, minimum version required for upgrade is v1.0  

For v1.0 and v1.1 versions, write the current digital version number to file conf/.version before upgrading

v1.0
```shell
echo 100 > conf/.version
```

v1.1
```shell
echo 110 > conf/.version
```



### Rename gocron Installation Directory
```shell
mv gocron gocron-old
```

### Download and Extract New Version of gocron
```shell
tar xvzf gocron-linux-amd64.tar.gz
$ ls
gocron gocron-old
```

### Copy log, data and conf Directories to the Newly Extracted Directory
```shell
cp -R gocron-old/log gocron
# From v1.5, data directory is no longer needed 
cp -R gocron-old/data gocron   
cp -R gocron-old/conf gocron
```

### Recursively Modify gocron Directory Owner

### Run gocron
```shell

cd gocron
./gocron web
```
