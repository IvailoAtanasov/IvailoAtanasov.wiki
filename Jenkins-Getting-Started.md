[Install Jenkins](https://www.jenkins.io/doc/book/installing/)
    
   * Install Java
   * Install Jenkins
   * Install Plugins - [Plugin information](https://plugins.jenkins.io/)
   * Create admin user
   * Set Jenkins URL 

[Install Jenkins with docker](https://www.jenkins.io/doc/book/installing/docker/)

# Install Jenkins with docer-compose
  * [Create docker-compose.yml](https://github.com/IvailoAtanasov/IvailoAtanasov/blob/master/docker-compose.yml)
  * Create jenkins user on the host server
  * Make sure uid:guid are the same on the host server and in docker-compose.yml
  * Setup global docker proxy if needed 

    ```bash
    mkdir -p /etc/systemd/system/docker.service.d/'
    vim /etc/systemd/system/docker.service.d/10_docker_proxy.conf
    # put inside
    [Service]
    Environment=HTTP_PROXY=http://http-proxy.example:8080
    Environment=HTTPS_PROXY=http://http-proxy.example:8080

    systemctl deamon-reload
    systemctl restart docker
    ```
  * Start the container 
    ```bash
    docker-compose up
    ```
[Managing Jenkins](https://www.jenkins.io/doc/book/managing/)

# Building applications with Freestyle Jobs
![jenkins build](https://devopsbyravi.files.wordpress.com/2018/09/anatomy-of-build.png?w=740)





