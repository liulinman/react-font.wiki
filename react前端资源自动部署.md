准备：服务器(安装docker)、远程连接工具MobaXterm、github仓库
服务器
47.108.140.63
root
464777LIUlin

## 远程连接服务器
使用MobaXterm连接服务器
![image](https://github.com/user-attachments/assets/3ae22b13-b5e9-4ebf-a8a3-d6a254dd549a)
以root权限登录
![image](https://github.com/user-attachments/assets/8ac63eb8-b82f-48a5-8976-f0e7793ecb80)
![image](https://github.com/user-attachments/assets/6630b287-de1d-40b7-8eda-bd8caf0808e6)
确保安装了docker
![image](https://github.com/user-attachments/assets/8d6935af-5d31-408d-a7c7-d9b56b333736)

## 服务器生成ssh登录的公钥和私钥
生成公钥和私钥的命令
`ssh-keygen -t rsa -b 2048`

