准备：服务器(安装docker)、远程连接工具MobaXterm、github仓库  
服务器  
47.108.140.63  
root  
464777LIUlin

## 1、远程连接服务器
使用MobaXterm连接服务器  

![image](https://github.com/user-attachments/assets/3ae22b13-b5e9-4ebf-a8a3-d6a254dd549a)
以root权限登录  

![image](https://github.com/user-attachments/assets/8ac63eb8-b82f-48a5-8976-f0e7793ecb80)
![image](https://github.com/user-attachments/assets/6630b287-de1d-40b7-8eda-bd8caf0808e6)
确保安装了docker  

![image](https://github.com/user-attachments/assets/8d6935af-5d31-408d-a7c7-d9b56b333736)

## 2、服务器生成ssh登录的公钥和私钥
* 生成公钥和私钥的命令，默认在/root/.ssh/下，id_rsa是私钥，id_rsa.pub是公钥，authorized_keys 是存放公钥的文件，它用于在服务器上配置允许的 SSH 公钥认证。  

`ssh-keygen -t rsa -b 2048 -f /root/.ssh/id_rsa`  

![image](https://github.com/user-attachments/assets/3d985437-da6b-49ca-85a1-c88968c143d7)

* 将公钥放在authorized_keys 文件里。可以直接复制进去，也可以使用命令复制。  
`cat /root/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys`  

* 将私钥保存在项目仓库的sercert里面
![image](https://github.com/user-attachments/assets/4d5a25f9-0195-4881-a4d2-2e45597c8514)  
![image](https://github.com/user-attachments/assets/f3673c92-f80e-419d-9d36-807019a8df64)  

## 3、项目根目录编写Dockerfile文件和nginx.conf文件、构建镜像
案例nginx.conf  
![image](https://github.com/user-attachments/assets/d8506c8b-5707-4a5d-a136-5a82f1d287bb)  

案例：Dockerfile  
![image](https://github.com/user-attachments/assets/d30a3212-e92a-4a4d-87fd-ec20a280f454)


## 4、编写yml文件 
在项目根目录下创建.githun/workflows/depoly.yml文件  

```
name: Deploy Docker to Server

on:
  push:
    branches:
      - main

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest

    steps:
      # Checkout 代码
      - name: Checkout code
        uses: actions/checkout@v2

      # 设置 Docker 构建环境
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      # 构建 Docker 镜像
      - name: Build Docker Image
        run: |
          docker build -t react:latest .

      # 将镜像保存为文件
      - name: Save Docker Image
        run: |
          docker save -o react.tar react:latest

      # 设置 SSH 密钥，用于 SSH 连接到服务器
      - name: Set up SSH
        uses: webfactory/ssh-agent@v0.5.3
        with:
          ssh-private-key: ${{ secrets.SERVER }}

      # 将镜像文件传输到远程服务器
      - name: Transfer Docker Image to Server
        run: |
          scp -o StrictHostKeyChecking=no react.tar root@47.108.140.63:/root/react.tar

      # 连接到服务器并部署 Docker 镜像
      - name: Deploy Docker Image to Server
        run: |
          ssh -o StrictHostKeyChecking=no root@47.108.140.63 << 'EOF'
            # 停止并删除当前正在运行的容器
            docker stop react || true
            docker rm react || true

            # 加载传输的 Docker 镜像
            docker load -i /root/react.tar

            # 运行新的容器
            docker run -d --name react -p 8080:80 react:latest
          EOF

```



## 验证 
只有在main分支push的时候，才会自动构建镜像，通过 SSH登录到目标服务器，并使用新构建的镜像运行容器。   
![image](https://github.com/user-attachments/assets/59ec22fa-432a-4752-8082-c36f232a68d2)  
访问  
![image](https://github.com/user-attachments/assets/326396cb-0e71-4953-9036-c968eb9dbb11)




