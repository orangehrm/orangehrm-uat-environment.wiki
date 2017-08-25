Users can add new virtualhost configurations for the apache server. Virtualhost configuration is already added for the five folders in the folder structure. 

Location of the configurations -
    /etc/httpd/sites-available/

Example conf file:
````````````````````````````````````````````````````````````````````````````
<VirtualHost *:443>
  ServerAdmin webmaster@orangehrm.com
  VirtualDocumentRoot /var/www/html/OHRMStandalone/OPENSOURCE/%0/symfony/web

  ErrorLog /etc/httpd/logs/error_log
  CustomLog /etc/httpd/logs/access_log common
  DocumentRoot /var/www/html/OHRMStandalone/OPENSOURCE/
  ServerName orangehrm.com
  ServerAlias *opensource-phantom.orangehrm.com
  <Directory /var/www/html/OHRMStandalone/OPENSOURCE/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order deny,allow
        Allow from all
    </Directory>

</VirtualHost>

`````````````````````````````````````````````````````````````````````````````````````````````````

1. Add vhost file to sites-available folder
2. Create symlink to sites-enabled folder
``````````````````````````````````````````````````````````````````````````````````````````````````````
    Eg: sudo ln -s /etc/httpd/sites-available/example.com.conf /etc/httpd/sites-enabled/example.com.conf
```````````````````````````````````````````````````````````````````````````````````````````````````````
3. Restart apache service
    service httpd restart

 