## Konfig neu laden

`fail2ban-client reload`

## Jail & Actions ausgeben

`fail2ban-client -d`

## Jail Status abfragen

```bash
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-botsearch
fail2ban-client status php-url-fopen
fail2ban-client status monit
fail2ban-client status postfix
fail2ban-client status ee-wordpress
```