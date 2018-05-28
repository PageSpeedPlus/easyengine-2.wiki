## Lynis - Universal Security Auditing Tool and Rootkit Scanner

Lynis (formerly rkhunter) is a security auditing tool for Linux and BSD based systems. It performs a detailed auditing of many security aspects and configurations of your system. Download the latest Lynis sources from `https://cisofy.com/download/lynis/`:

### Install Lynis security scanner

```
cd /tmp
wget https://cisofy.com/files/lynis-2.6.1.tar.gz
tar xvfz lynis-2.6.1.tar.gz
mv lynis /usr/local/
ln -s /usr/local/lynis/lynis /usr/local/bin/lynis
```

This will install Lynis to the directory `/usr/local/lynis` and creates a symlink for easy access. Now run `lynis update info` to check if you use the latest version.

### Now you can scan your system for rootkits by running:

`lynis audit system`

Lynis will perform a few checks and then stops to give you some time to read the results. Press [ENTER] to continue with the scan. At the end, it will show you a summary of the scan.

To run Lynis non-interactively, start it with the `--quick` option:

`lynis --quick`

### Run Lynis every night a 3:00h.

To run Lynis automatically at night, use `crontab -e` and add:

`0 3 * * * /usr/local/bin/lynis --quick 2>&1 | mail -s "lynis output of my server" you@yourdomain.com)`

Replace the email address with your real address. 

***

## Linux Malware Detect

`maldet -a /var/www -b --report SCANID danibieli.1185@gmail.com`

### Update Linux Malware Detect

```bash
export version=1.6.2
apt-get -y install clamav clamav-daemon clamdscan
cd /tmp/
curl -O http://www.rfxn.com/downloads/maldetect-current.tar.gz
tar -zxvf maldetect-current.tar.gz
rm maldetect-current.tar.gz
cd maldetect-$version
bash install.sh
wget -O /usr/local/maldetect/conf.maldet https://raw.githubusercontent.com/PageSpeedPlus/easyengine/master/usr/local/maldetect/conf.maldet
```

Use the below command to update your LMD.

`maldet -d`

To update LMD signatures, run:

`maldet -u`

***
