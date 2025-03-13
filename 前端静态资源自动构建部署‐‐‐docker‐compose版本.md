## 1、安装docker-compose
* linux上安装  
```sudo curl -L "https://github.com/docker/compose/releases/download/$(curl -s https://api.github.com/repos/docker/compose/releases/latest | jq -r .tag_name)/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose```  

* 为 Docker Compose 二进制文件赋予执行权限  
```sudo chmod +x /usr/local/bin/docker-compose```  

* 验证安装
```docker-compose --version```    

![image](https://github.com/user-attachments/assets/a6530072-eacf-44aa-9d0e-818efed9deeb)  

## 2、






