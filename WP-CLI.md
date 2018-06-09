# WP-CLI

## Installieren Ins Home Verzeichnis

```
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
chmod 755 wp-cli.phar mv wp-cli.phar ~/bin/wp
wp cli update
```

### WP-CLI Erweiterungen

`wp package install  wp-cli/find command`

## Verzeichnis

`cd /var/www/speedword.press/htdocs/`
`wp --path=/var/www/speedword.press/htdocs/ comment list`

## Installation

**Verzeichnis erstellen & WordPress downloaden**

`wp core download --path=wpclidemo.dev`

Output:

```bash
Creating directory '/srv/www/wpclidemo.dev/'.
Downloading WordPress 4.6.1 (en_US)...
```

## Update

`wp core update`

`wp db update`

`wp core config --dbname=testing --dbuser=wp --dbpass=securepswd --dbprefix=myprefix_ --extra-php <<PHP define( 'WP_DEBUG', true ); PHP`

## Core Konifg

`wp rewrite structure --category_base '/kat/' --tag-base '/tag/' '/%post_id%'`

## Plugins

`wp plugin list`

`wp plugin status`

`wp plugin update fb-instant-articles`

`wp plugin update --all`

### wp plugin install --activate

`wp plugin activate nginx-helper`

`wp plugin install <plugin|zip|url>... [--version=<version>] [--force] [--activate] [--activate-network]`

`wp plugin install --activate w3-total-cache`
 
`wp plugin install https://example.org/plugins/my-super-commercial-plugin.zip --activate my-super-commercial-plugin`

### wp plugin uninstall --deactivate 

`wp plugin deactivate w3-total-cache`

`wp plugin uninstall w3-total-cache`

`wp plugin uninstall --deactivate w3-total-cache`

## DB

`wp db export --path=/var/www/speedword.press/htdocs/ /var/www/speedword.press/export.sql `

`wp db import /tmp/import.sql`

`sudo wp db export --path=/var/www/speedword.press/htdocs/ /var/www/speedword.press/export.sql --allow-root`

`wp db cli --path=/var/www/speedword.press/htdocs/`