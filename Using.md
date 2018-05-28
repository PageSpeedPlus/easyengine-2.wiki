## Profile & Accounts

* [AbuseIPDB](https://www.abuseipdb.com/user/20221)

## EasyEngine

[HTTP Authentifizierung Global konfigurieren](https://easyengine.io/docs/commands/secure/)

```bash
ee secure --auth [Optional user name] [Optional password]
ee secure --port [Optional port no]
ee secure --ip [Optional comma separated IPs]
```

[Standartkonfig für Websiten festlegen](https://github.com/PageSpeedPlus/easyengine/wiki/Easy-Engine#standartkonfig-f%C3%BCr-websiten)

`nano /etc/ee/ee.conf`

## [Dashboard](https://159.89.6.233:22222/)

**Datenbank**

* [Adminer](https://159.89.6.233:22222/db/adminer/)
* [Adminer Editor](https://159.89.6.233:22222/db/adminer-editor/)
* [Anemometer](https://159.89.6.233:22222/db/anemometer/)
* [phpMyAdmin](https://159.89.6.233:22222/db/pma/)

**Cache**

* [Memcache](https://159.89.6.233:22222/cache/memcache/)
* [Redis](https://159.89.6.233:22222/cache/redis/phpRedisAdmin/)
* [Opcache](https://159.89.6.233:22222/cache/opcache/opgui.php)

**PHP**

* [PHP Info](https://159.89.6.233:22222/php/info.php)
* [Alo](Alo)

**Monitoring**

* [Monit](http://159.89.6.233:2812/)
* [Amplify](https://amplify.nginx.com/dashboard/)

**Files**

* [Extplorer](https://159.89.6.233:22222/files/)

## Fail2Ban

**Zeige die letzten Aktivitäten von Fail2Ban**

`tail -f /var/log/fail2ban.log`

## UFW

**Zeigt die installierten Dienste des Servers an.**

`netstat -tulpn`