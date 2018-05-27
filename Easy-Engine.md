## Konventionen & Dateisystemlayout

Wichtig: Sie können easyengine verwenden, welches die WordPress-Nginx Siteverwaltung automatisiert.

Es gibt ein berühmtes Sprichwort, das so lautet:

Ein Ort für alles und jeden an seinem Platz!

Das ist nicht zu leugnen. Daher widmen wir eine spezielle Seite für alle Konventionen, die wir in Wordpress-Nginx Tutorials verwendet haben.

Diese Seite könnte ein wenig langweilig zu lesen sein. Aber es wird Ihnen helfen, alle verwendeten Konventionen in den Griff zu bekommen. Du wirst mir definitiv dafür danken, wenn du am Ende etwas brechen wirst. In diesem Panikmoment hilft Ihnen diese Seite bei der schnellen Fehlerbehebung.

### Dateisystem-Layout

Bitte beachten Sie, dass das folgende Layout für Ubuntu 12.04 LTS gilt. Die meisten von ihnen sind Standardspeicherorte für entsprechende Pakete. Bleiben Sie bei der Standardeinstellung, werden Sie uns vor einigen Schwierigkeiten bewahren. Unter nicht-Ubuntu / Debian OS können einige Standorte variieren.

#### Nginx

##### Configuration Files:

* `/etc/nginx/` – all nginx related configuration will be in this folder
* `/etc/nginx/nginx.conf `– THE (main) nginx configuration file
* `/etc/nginx/sites-available/` – nginx configuration for different sites will be available here
* `/etc/nginx/sites-enables/` – symlinks to nginx configuration files which are “active”

##### Log Files:

* `/var/log/nginx/` – default log directory for nginx. We will use this for logs of all sites we will create.
* `/var/log/nginx/example.com.access.log` – access log file for example.com
* `/var/log/nginx/example.com.error.log` – error log file for example.com
* `/etc/logrotate.d/nginx` – this file control log-rotation policy for nginx related log files

#### PHP

##### Configuration Files:

* `/etc/php5/` – all php related configuration will be in this folder
* `/etc/php5/fpm/php.ini` – THE (main) php configuration file
* `/etc/php5/fpm/php-fpm.conf` – FPM related settings
* `/etc/php5/fpm/conf.d/www.conf` – “www” i.e. default pool related settings

##### Log Files:

Note: You may not find following files by default. They were added in by us.

* `/var/log/php5-fpm/` – php related to logs. you should check this if you feel your site is slow or broken
* `/var/log/php5-fpm/slow.log` – this file will help you find slow php scripts
* `/var/log/php5-fpm/php.log` – this file will help you find slow php scripts
* `/etc/logrotate.d/php5-fpm` – this file control how long php logs will be maintained

#### MariaDB

##### Configuration Files:

* `/etc/mysql/my.cnf` – this is mysql configuration file (not folder)

##### Log Files:

* `/var/log/mysql/mysql.log` – mysql general/error logs
* `/var/log/mysql/mysql-slow.log` – this file will help you find slow mysql queries
* `/etc/logrotate.d/mysql-server` – this file control how long php logs will be maintained

#### Website Structure

Following is the convention we will be using for WordPress as well as non-WordPress sites.

* `/var/www` – all your websites will be here
* `/var/www/example.com` – everything related to example.com will be inside this folder
* `/var/www/example.com/htdocs` – this is web-root for example.com. Its like DocumentRoot in Aapche. You will put WordPress will here.
* `/var/www/example.com/logs` – contains logs for example.com only.
* `/var/www/example.com/logs/access.log` – contains access.logs for example.com only. If you want to use a tool like AWStat then this is the server-log file you will need. This is a symbolic link to /var/log/nginx/example.com.access.log file.
* `/var/www/example.com/logs/error.log` – contains error.logs for example.com only. This will help you in debugging. It captures some PHP related error as well. This is a symbolic link to /var/log/nginx/example.com.error.log file.
* `/var/www/example.com/wp-content` – in case you want to keep wp-content outside web-accessible folder. I will NOT cover this in this tutorial. Consider this is an exercise for yourself!

### Anmerkungen:

#### Einige Anmerkungen zur oben genannten Website-Struktur:

Die folgende Struktur berücksichtigt keine Shared-Hosting-Szenarien, bei denen sich im Allgemeinen alle Websites für einen Benutzer in seinem Home-Verzeichnis befinden. Etwas wie `/home/bill/www` oder `/home/bill/public_html`
Subdomains werden wie Domains behandelt. Sie befinden sich direkt unter `/var/www` mit ihrem eigenen Ordner `htdocs` und logs. z.B. subdomain.example.com verwendet das Verzeichnis `/var/www/subdomain.example.com`

#### Hinweise zu den Dateien `access.log` und `error.log` für Websites:

Sie haben vielleicht bemerkt, dass Sie `access.log` & `error.log` für eine Domain auf zwei Arten überprüfen können - entweder im Log-Ordner unter Domain oder im Log-Ordner von Nginx. Es gibt wenige Gründe für diese Art von Setup:

Wenn Sie alle Log-Dateien unter `/var/log/nginx` location aufbewahren, können Sie Dinge wie die Logrotation und die Datenträgerbereinigung sehr einfach machen. Auch das Überprüfen von Protokollen für alle auf Ihrem nginx-Server gehosteten Sites oder für alle Subdomains für eine Top-Level-Domain ist einfach.

Site-spezifische Protokollordner können das Debuggen vereinfachen. Aus Sicherheitsgründen möchten Sie möglicherweise auch einen Benutzer erstellen und ihm nur Zugriff auf eine bestimmte Site gewähren. In diesem Fall können wir auf Protokolle für diese Site zugreifen (falls erforderlich).

Links:

* [Conventions & File System Layout](https://easyengine.io/wordpress-nginx/tutorials/conventions/)
* [FAQs](https://easyengine.io/faq/)