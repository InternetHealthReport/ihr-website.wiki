Apache configuration (/etc/httpd/conf/httpd.conf) need this:

<Directory /srv/http/ihr>
FallbackResource /ihr/
</Directory>