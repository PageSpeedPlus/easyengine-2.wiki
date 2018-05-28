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

### To run Lynis non-interactively, start it with the `--quick` option:

`lynis --quick`

To run Lynis automatically at night, use `crontab -e` and add:

`0 3 * * * /usr/local/bin/lynis --quick 2>&1 | mail -s "lynis output of my server" you@yourdomain.com)`

This will run Lynis every night a 3:00h. Replace the email address with your real address.

***




