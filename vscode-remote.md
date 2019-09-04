* 配置ssh
`ssh-copy-id -i ~/.ssh/id_rsa.pub root@10.88.2.32`

* vscode 配置远程连接
``` yaml 
Host 10.88.2.32
    User root
    HostName 10.88.2.32
    Port 22
    IdentityFile ~/.ssh/known_hosts
    LocalForward 127.0.0.1:27017 127.0.0.1:9900
```