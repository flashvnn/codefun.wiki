## List top 5 biggestfiles
```bash
du -a /var | sort -n -r | head -n 10
``` 

## Search string in files
```
grep -rnw '/path/to/somewhere/' -e 'pattern'
```

## systemctl: command not found
```bash
sudo apt-get install systemd
```

## Remove all php with ubuntu
```
sudo apt-get purge php.*
```
**OR**
```
sudo apt-get purge `dpkg -l | grep php| awk '{print $2}' |tr "\n" " "`
```

## restart nginx
```bash
sudo /etc/init.d/nginx restart
```

## nginx with php fpm
```
server {
        listen 80;
        server_name drupal8.test www.drupal8.test;
        root /var/www/drupal8.test;
        index index.php;

        location / {
                try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            fastcgi_pass unix:/run/php/php7.1-fpm.sock;
            include snippets/fastcgi-php.conf;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }

        location ~ /\.ht {
                deny all;
        }
}

```
## uninstall nginx
```
sudo apt-get remove nginx nginx-common # Removes all but config files.

sudo apt-get purge nginx nginx-common # Removes everything.
```
## Client-side-certificate Nginx
```
https://fardog.io/blog/2017/12/30/client-side-certificate-authentication-with-nginx/
```

## PHP cli check loaded config files

```
php --ini |grep Loaded
```

## Add new user and password
```
useradd testuser
passwd testuser
```
Add new user to group
```
useradd testuser1 -G testgroup
passwd testuser1
useradd testuser2 -g 1002
passwd testuser2
```
## CentOS 7 open port
```
sudo firewall-cmd --permanent --add-port=53/tcp
sudo firewall-cmd --permanent --add-port=53/udp
sudo firewall-cmd --reload
```

Mail ports

```
Simple Mail Transfer Protocol (SMTP): 25 on TCP
Secure SMTP (SMTPS): 465 on TCP
Mail Submission Agent (MSA): 587 on TCP
Post Office Protocol 3 (POP3): 110 on TCP
Secure POP3: 995 on TCP
Internet Message Access Protocol (IMAP): 143 on TCP
Secure IMAP (IMAP SSL): 993 on TCP

$ sudo firewall-cmd --permanent --add-port=25/tcp
$ sudo firewall-cmd --permanent --add-port=465/tcp
$ sudo firewall-cmd --permanent --add-port=587/tcp
$ sudo firewall-cmd --permanent --add-port=995/tcp
$ sudo firewall-cmd --permanent --add-port=993/tcp
$ sudo firewall-cmd --permanent --add-port=143/tcp
$ sudo firewall-cmd --permanent --add-port=110/tcp
$ sudo firewall-cmd --reload

```
