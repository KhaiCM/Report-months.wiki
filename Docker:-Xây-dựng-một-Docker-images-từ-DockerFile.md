Trong bài trước tôi đã giới thiệu về docker và các khái niệm cơ bản trong docker. Trong bài này tôi sẽ thực hành xây dựng một DockerFile từ đó build một Docker images.

## Setup

Để bắt đầu với docker thì trước hết chúng ta cần phải thực hiện bước đầu tiên là cài đặt docker. Trong bài này tôi chủ yếu làm việc trên ubuntu nên tôi các hướng dẫn sẽ focus vào ubuntu
- các bạn có thể cài đặt docker theo link này [Install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
 ## Tìm hiểu về DockerFile

Dockerfile là một file text, trong đó chứa các dòng chỉ thị để khi ta nhập lệnh

`docker build -t nameimage:version --force-rm -f Dockerfile .`

***Chú ý:*** Dấu . ở cuối lệnh docker build ở trên, có nghĩa tìm file có tên Dockerfile ở thư mục hiện tại.

-t nameimage:version là đặt tên và tag được gán cho image mới tạo ra.

 Khi chạy lệnh trên thì Docker một cách tự động bằng cách đọc các chỉ thị (instruction) đã được khai báo đọc và chạy theo chỉ thị đó để cuối cùng bạn có một image mới theo nhu cầu. 

## Cú pháp DockerFile

- Các lệnh là các chỉ thị, được docker quy định. Khi khai báo, các bạn phải viết chữ in hoa.
- Các arguments là đoạn nội dung mà chỉ thị sẽ làm gì.
- Một Dockerfile phải bắt đầu bằng chỉ thị `FROM`  để khai báo base image nào sẽ được sử dụng để làm nền tảng xây dựng image
- Các lệnh cơ bản sử dụng trong DockerFile đã được tôi giới thiệu ở bài trước
## Tạo một DockerFile đầu tiên

Trong bài viết này tôi sẽ xây dựng một DockerFile để cài đặt nginx và php-fpm bởi vì sau bài này tôi sẽ tiến hành build docker để chạy Laravel trên đó

Mà để chạy được laravel trên đó thì ta cần tới **PHP** 

- Để chạy được code PHP ta cần 1 bạn tên gọi là "handler", ý là code PHP không phải cứ thế ăn ngay chạy luôn được, cần phải có một anh bạn đảm nhận nhiệm vụ thực thi code PHP. Và ở thời điểm hiện tại thì PHP-FPM là phổ biến nhất, nên ta sẽ dùng PHP-FPM
- Thường thường hay thực tế thì mình thấy là hầu hết thì ta sẽ dùng cùng với một webserver như Apache hay Nginx trong việc vận hành ứng dụng PHP (Laravel). Vì Nginx hiện tại cực kì phổ biến và mạnh mẽ vượt trội nhiều so với Apache. Nên ta sẽ dùng Nginx nhé. Ngoài ra, ta cần thêm Supervisord cho phép khởi động Nginx và Php-fpm mỗi khi chúng ta start container trong cùng một command 

Tiến hành vào việc thôi nào :1st_place_medal: 

```
//Tạo folder chứa DockerFile
$ mkdir Docker_images
// Di chuyển tới folder vừa tạo 
$ cd Docker_images
// Tạo file
$ touch Dockerfile
```
Sau đó ta xây dựng file với nội dung như sau: 
```
#Download base image ubuntu 16.04
FROM ubuntu:16.04
 
# Update Software repository
RUN apt-get update
 
# Install nginx, php-fpm and supervisord from ubuntu repository
RUN apt-get install -y nginx php7.0-fpm supervisor && \
    rm -rf /var/lib/apt/lists/*
 
#Define the ENV variable
ENV nginx_vhost /etc/nginx/sites-available/default
ENV php_conf /etc/php/7.0/fpm/php.ini
ENV nginx_conf /etc/nginx/nginx.conf
ENV supervisor_conf /etc/supervisor/supervisord.conf
 
# Enable php-fpm on nginx virtualhost configuration
COPY default ${nginx_vhost}
RUN sed -i -e 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' ${php_conf} && \
    echo "\ndaemon off;" >> ${nginx_conf}
 
#Copy supervisor configuration
COPY supervisord.conf ${supervisor_conf}
 
RUN mkdir -p /run/php && \
    chown -R www-data:www-data /var/www/html && \
    chown -R www-data:www-data /run/php
 
# Volume configuration
VOLUME ["/etc/nginx/sites-enabled", "/etc/nginx/certs", "/etc/nginx/conf.d", "/var/log/nginx", "/var/www/html"]
 
# Configure Services and Port
RUN chmod +x start.sh
COPY start.sh /start.sh
CMD ["./start.sh"]
 
EXPOSE 80 443
```
Giải thích các lệnh trên

`#Download base image ubuntu 16.04
FROM ubuntu:16.04`

base image mà chúng ta muốn sử dụng bằng lệnh FROM ở đây là image Ubuntu16.04.

`# Update Ubuntu Software repository
RUN apt-get update`

Update Ubuntu software bên trong Dockerfile bằng lệnh RUN

`# Install nginx, php-fpm and supervisord from ubuntu repository
RUN apt-get install -y nginx php7.0-fpm supervisor && \
   rm -rf /var/lib/apt/lists/*`

Tiến hành cài đặt Nginx, php-fpm, supervisord cho image của chúng ta

`#Define the ENV variable
ENV nginx_vhost /etc/nginx/sites-available/default
ENV php_conf /etc/php/7.0/fpm/php.ini
ENV nginx_conf /etc/nginx/nginx.conf
ENV supervisor_conf /etc/supervisor/supervisord.conf`

`# Enable php-fpm on nginx virtualhost configuration
COPY default ${nginx_vhost}
RUN sed -i -e 's/;cgi.fix_pathinfo=1/cgi.fix_pathinfo=0/g' ${php_conf} && \
    echo "\ndaemon off;" >> ${nginx_conf}`

Ở giai đoạn này, tất cả các ứng dụng đã được cài đặt, việc chúng ta cần làm tiếp theo là tiến hành config cho chúng. Chúng ta sẽ tiến hành config Nginx để nó có thể sử lý các ứng dụng PHP bằng cách chỉnh sửa config của default virtual host. Chúng ta có thể thay thế mới hoàn toàn bằng file config của mình hoặc có thể chỉnh sửa với lệnh 'sed'.

`#Copy supervisor configuration
COPY supervisord.conf ${supervisor_conf}`

Tiếp theo, tiến hành config Supervisord cho Nginx và PHP-FPM. Chúng ta sẽ thay thế file config default của Supervisord bằng một file config mới sử dụng lệnh 'COPY của Dockerfile

`RUN mkdir -p /run/php && \
    chown -R www-data:www-data /var/www/html && \
    chown -R www-data:www-data /run/php`

Bây giờ, tạo một đường đẫn mới để lưu php-fpm sock file và cấp quyền owner cho /var/www/html và PHP thành www-data

`# Volume configuration
VOLUME ["/etc/nginx/sites-enabled", "/etc/nginx/certs", "/etc/nginx/conf.d", "/var/log/nginx", "/var/www/html"]`

Tiếp theo, định nghĩa volumn để chúng ta có thể mount list directory vào host machine:

`# Configure Services and Port
COPY start.sh /start.sh
CMD ["./start.sh"]

EXPOSE 80 443`

Cuối cùng, định nghĩa default command cho container và mở port cho http và https. Chúng ta sẽ tạo một file start.sh cho default CMD command khi mà container được khởi chạy.

Tiếp theo chúng ta cần tạo các file default.conf, supervisord.conf, start.sh, cùng cấp với DockerFile
```
touch default
touch supervisord.conf
touch start.sh
```
Trong file default.conf

```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name localhost;

    error_log /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.0-fpm.sock;
    }

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny all;
    #}
}
```

Trong file supervisord.conf 
```
[unix_http_server]
file=/dev/shm/supervisor.sock   ; (the path to the socket file)

[supervisord]
logfile=/var/log/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=info                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=false               ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)
user=root             ;

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///dev/shm/supervisor.sock ; use a unix:// URL  for a unix socket

; The [include] section can just contain the "files" setting.  This
; setting can list multiple files (separated by whitespace or
; newlines).  It can also contain wildcards.  The filenames are
; interpreted as relative to this file.  Included files *cannot*
; include files themselves.

[include]
files = /etc/supervisor/conf.d/*.conf


[program:php-fpm7.0]
command=/usr/sbin/php-fpm7.0 -F
numprocs=1
autostart=true
autorestart=true

[program:nginx]
command=/usr/sbin/nginx
numprocs=1
autostart=true
autorestart=true
```

Trong file start.sh 
```
#!/bin/sh

/usr/bin/supervisord -n -c /etc/supervisor/supervisord.conf
```

Sau khi đã xây dựng xong giờ đến bước build Docker Images với Dockerfile vừa tạo với lệnh tôi đã đề cập bên trên : 
`docker build -t docker_nginx .`

để kiếm tra xem image của chúng ta đã tạo được hay chưa chúng ta cần chạy lệnh : `docker images`

Sau khi đã build được image đến bước tiếp theo chúng ta cần build một container dựa trên image vừa tạo 

Chúng ta tạo một thư mục webroot
sau đó thực thi lệnh sau để tạo một container từ image trên

`docker run -d -v /webroot:/var/www/html -p 9000:80 --name viblo_test nginx_image`

Giải thích một chút về lệnh trên : 

`-v /webroot:/var/www/html:` Thư mục /webroot ở trên host machine sẽ được rewrite vào thư mục /var/www/html ở trong container.
`-p 9000:80:` 'viblo_test' container chạy trên cổng 9000 của host machine
`--name viblo_test nginx_image:` Tạo mới container với tên 'viblo_test', dựa trên docker image 'nginx_images'.

Cuối cùng để kiểm tra xem container vừa tạo 
Chúng ta tạo một file test.html trong thư mục webroot với nội dung:

`<h2>test nginx , php-fpm với docker </h2>`

Sau đó lưu lại file và truy cập vào đường dẫn (http://localhost:9000/text.html) để xem kết quả 
