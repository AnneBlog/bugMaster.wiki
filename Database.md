# 1 MySQL
## 1.1 安装    
    wget  http://repo.mysql.com//mysql57-community-release-el6-8.noarch.rpm  
    yum localinstall mysql57-community-release-el6-8.noarch.rpm  
    yum install -y mysql-community-server  
    service mysqld start   
    grep 'temporary password' /var/log/mysqld.log  
    mysql -uroot -p  
    ALTER USER 'root'@'localhost' IDENTIFIED BY 'xxxxxx';  

## 1.2. MySQL服务管理  
    service mysqld start  
    service mysqld stop  
    service mysqld restart    

# 2 Redis  
## 2.1 redis安装   
    wget http://download.redis.io/releases/redis-3.0.7.tar.gz  
    tar xzf redis-3.0.7.tar.gz   
    cd redis-3.0.7  
    make  

    注：1.若提示Redis need tcl 8.5 or newer  
        wget http://downloads.sourceforge.net/tcl/tcl8.6.1-src.tar.gz    
        tar -xzvf tcl8.6.1-src.tar.gz    
        cd  tcl8.6.1/unix  
        ./configure  
        make  
        make install  

## 2.2 启动服务   
    ./path/redis-server  

## 2.3 启动客户端   
  ./path/redis-cli  

# 3 MongoDB
## 3.1 Mongodb安装  
    vim /etc/yum.repos.d/mongodb-org-3.2.repo  
    [mongodb-org-3.2]  
    name=MongoDB Repository    
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.2/x86_64/   
    gpgcheck=1  
    enabled=1  
    gpgkey=https://www.mongodb.org/static/pgp/server-3.2.asc  

    yum install -y mongodb-org  
    yum install -y mongodb-org-3.0.4 mongodb-org-server-3.0.4 mongodb-org-shell-3.0.4 mongodb-org-mongos-3.0.4 mongodb-org-tools-3.0.4 