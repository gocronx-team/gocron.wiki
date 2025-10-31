[English](Home.md) | [中文](../zh-CN/安全-TLS双向认证.md) | [Back to Directory](Home.md)

---

Configure TLS mutual authentication, supported from v1.2.2  
To ensure data transmission and task node gocron-node security, it is strongly recommended to enable  

### Download Certificate Creation Tool
Go language installation required
```shell
$ git clone https://github.com/square/certstrap
$ cd certstrap
$ ./build
```

### Generate CA Certificate
Leave password empty
```shell
$ bin/certstrap init --common-name "Root CA"

Created out/Root_CA.key
Created out/Root_CA.crt
Created out/Root_CA.crl
```

### Generate Server (gocron-node) Certificate and Private Key
```shell
$ # 172.16.10.128 is the gocron-node server IP, must be the same as the IP configured in the gocron backend task node
$ bin/certstrap request-cert --ip 172.16.10.128

Created out/172.16.10.128.key
Created out/172.16.10.128.csr

$ certstrap sign --CA "Root CA" --years 10 172.16.10.128

Created out/172.16.10.128.crt from out/172.16.10.128.csr signed by out/Root_CA.key
```

### Generate Client (gocron) Certificate and Private Key
```shell
$ bin/certstrap request-cert --ip 127.0.0.1

Created out/127.0.0.1.key
Created out/127.0.0.1.csr

$ bin/certstrap sign --CA "Root CA" --years 10 127.0.0.1

Created out/127.0.0.1.crt from out/127.0.0.1.csr signed by out/Root_CA.key
```

### Copy Certificates
```shell
$ ll

391190 -r--r--r-- 1 root root 1521 Sep 7 22:09 127.0.0.1.crt * Client gocron certificate
391188 -r--r--r-- 1 root root  936 Sep 7 22:09 127.0.0.1.csr  
391189 -r--r----- 1 root root 1679 Sep 7 22:09 127.0.0.1.key * Client gocron private key
391182 -r--r--r-- 1 root root 1525 Sep 7 22:04 172.16.10.128.crt * Server gocron-node certificate
391148 -r--r--r-- 1 root root  944 Sep 7 21:57 172.16.10.128.csr
391181 -r--r----- 1 root root 1679 Sep 7 21:57 172.16.10.128.key * Server gocron-node private key
391147 -r--r--r-- 1 root root  922 Sep 7 21:55 Root_CA.crl
391143 -r--r--r-- 1 root root 1757 Sep 7 21:55 Root_CA.crt * CA certificate
391144 -r--r----- 1 root root 3243 Sep 7 21:55 Root_CA.key 
```

Root_CA.crt    
172.16.10.128.key   
172.16.10.128.crt   
Copy the above 3 files to the gocron-node server  
Modify the private key 172.16.10.128.key permissions, can only be read by the user running gocron-node
```
 chmod 600 172.16.10.128.key
```
Start gocron-node
```shell
./gocron-node -enable-tls -ca-file Root_CA.crt -cert-file 172.16.10.128.crt -key-file 172.16.10.128.key
```


Root_CA.crt  
127.0.0.1.crt    
127.0.0.1.key   
Copy the above 3 files to the gocron server  
Modify the private key 127.0.0.1.key permissions, can only be read by the user running gocron
```shell
  chmod 600 127.0.0.1.key  
```
Add certificate path in configuration file conf/app.ini
```ini
enable_tls = true
ca_file    = /path/to/Root_CA.crt
cert_file  = /path/to/127.0.0.1.crt
key_file   = /path/to/127.0.0.1.key
```
Restart gocron
