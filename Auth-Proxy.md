The `--auth-header` command-line flag will configure ttyd to let a HTTP reverse proxy handle authentication.

Here is an example to make Apache's basic auth work with ttyd's auth proxy:

**Running ttyd**

> **Security NOTICE**: Since the auth proxy feature will make ttyd trust any request with none empty `X-WEBAUTH-USER` header value, you should always start ttyd on a unix domain socket. If you really want ttyd to listen on an IP or interface, do not forget to block direct requests to ttyd that you do not trust with your firewall (for example: iptables on linux).
 
```bash
ttyd -i /tmp/ttyd.sock -H X-WEBAUTH-USER bash
```

To make Apache work, we also need to allow `www-user` to access the unix domain socket file:

```
sudo chown www-data:www-data /tmp/ttyd.sock
```

**Running Apache**

add the configuration to you apache conf:

```apache
<VirtualHost *:80>
    <Proxy *>
        AuthType Basic
        AuthName ttydAuthProxy
        AuthBasicProvider file
        AuthUserFile /etc/apache2/ttyd_htpasswd
        Require valid-user

        RewriteEngine On
        RewriteRule .* - [E=PROXY_USER:%{LA-U:REMOTE_USER},NS]
        RequestHeader set X-WEBAUTH-USER "%{PROXY_USER}e"
    </Proxy>

    RequestHeader unset Authorization

    ProxyRequests Off
    ProxyPass /ws unix:/tmp/ttyd.sock|ws://localhost/ws
    ProxyPass / unix:/tmp/ttyd.sock|http://localhost/
    ProxyPassReverse / unix:/tmp/ttyd.sock|http://localhost/
</VirtualHost>
```