# Installation/Setup

***

## Non-root User erstellen

```bash
adduser ee
usermod -a -G sudo ee
```

***

## Hostnamen setzen

```bash
nano /etc/hostname
nano /etc/hosts
reboot
```

**Nach den Anpassungen ist ein `reboot` zwingend nötig**

### Hostname testen

```bash
hostname
hostname -f
```

Ergebnis sollte so aussehen:

```bash
ee
ee.example.com
```

***

## Ubuntu 16.04 - Grundkonfiguration

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/ubuntu-16.04.sh)
```

***

## UFW Firewall einrichten & Cloudflare IPs whitelisten

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/ufw.sh)
```

### Cron Job erstellen

```bash
crontab -e
```

Einmal pro Woche die IPs von Cloudflare aktualisieren.

```bash
0 0 * * 1 /home/tools/cloudflare-ufw.sh > /dev/null 2>&1
```

***

## Syntax Highlighten im nano Editor

```bash
git clone https://github.com/scopatz/nanorc.git /usr/share/nano-syntax-highlighting/
echo "include /usr/share/nano-syntax-highlighting/*.nanorc" >> /etc/nanorc
```

***

## MariaDB 10.2 installieren

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/mariadb.sh)
```

***

## EasyEngine installieren

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/easyengine.sh)
```

***

## NGiNX kompilieren

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/VirtuBox/nginx-ee/master/nginx-build.sh)
```

***

## NGiNX konfigurieren

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/nginx.sh)
```

### Cron Job erstellen

```bash
crontab -e
```

Einmal pro Woche die GeoIP Datenbank aktualisieren.

```bash
0 0 * * 1 /home/tools/nginx-geoip-update.sh > /dev/null 2>&1
```

***

## Fail2Ban

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/fail2ban.sh)
```

***

## Monit

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/bash/monit.sh)
```

***

## Amplify

```bash
curl -L -O https://github.com/nginxinc/nginx-amplify-agent/raw/master/packages/install.sh
API_KEY='' sh ./install.sh
```

## Linux Malware Detect

```bash
bash <(wget --no-check-certificate -O - https://raw.githubusercontent.com/PageSpeedPlus/kit/master/linux-malware-detect.sh)
```