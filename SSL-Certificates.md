# SSL Certificates

SSL certificates will be supported in develop and master branch soon. Currently they are available in `v1.0b` branch. There as default **platform-launcher** is creating self certified SSL files and puts them in `data/keys/ssl`. The files expected are `server.key` and `server.cert`. These files are mounted inside **Nginx** container to /etc/ssl.

To install your own certificates you have to do the following:
* Build the full system first by `make`
* Copy your keys data/keys/ssl directory
* Edit the config file of **Nginx** to insert your server name (as stated in cert). The config is found in `oisp-frontent/public-interface/nginx/default.conf`
* Remove the **Nginx** container and image by `docker rm platformlauncher_nginx_1` and `docker rmi platformlauncher_nginx
* Make **Nginx** container again by typing `make`
* The service should listen on 443 and 80 and now using your cert for HTTPS connections.
