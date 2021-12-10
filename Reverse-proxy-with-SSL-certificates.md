Please find a below an example of a NGINX configuration to use it as a reverse proxy with SSL certificates


```
server {
    listen 80;
    server_name yourdomain.tld;
    server_tokens off;

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name yourdomain.tld;
    server_tokens off;

    location / {
        proxy_pass  http://172.17.0.1:8080; # docker bridge interface
        proxy_set_header    Host                $http_host;
        proxy_set_header    X-Real-IP           $remote_addr;
        proxy_set_header    X-Forwarded-For     $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Proto   https;
    }

    ssl_certificate path/to/fullchain.pem; # managed by Certbot
    ssl_certificate_key path/to/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
```