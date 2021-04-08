**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

Here we will configure our web server of choice to serve our application.

- [Apache](#apache)
- [Nginx](#nginx)

## Apache

To customize our VirtualHost in Apache, replace the blocks in the
`httpd-vhosts.conf` file located in Apache's configuration directory.

For XAMPP, this file is located at
`<XAMPP Installation Directory>/apache/conf/extra/httpd-vhosts.conf`.

```apache
<VirtualHost *:80>
    DocumentRoot "/path/to/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:80>
    DocumentRoot "/path/to/htdocs/animethemes-server/public"
    ServerName animethemes.local
</VirtualHost>
```

Where we can adjust the ServerName of the latter block to our liking.

## Nginx

Install `php-fpm` and create a `server` block in our Nginx config with the
desired hostname in the `server_name` directive like the following example:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name animethemes.local;

    root /var/www/animethemes-server/public;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.0-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```