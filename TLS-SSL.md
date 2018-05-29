## ACME

https://kb.virtubox.net/knowledgebase/how-to-issue-wildcard-ssl-certificate-with-acme-sh-nginx/

`acme.sh --issue -d wpnginx.tk -d *.wpnginx.tk --dns dns_cf --keylength ec-384 `

```
[Tue May 29 09:46:46 UTC 2018] Your cert is in  /home/ee/.acme.sh/wpnginx.tk_ecc/wpnginx.tk.cer
[Tue May 29 09:46:46 UTC 2018] Your cert key is in  /home/ee/.acme.sh/wpnginx.tk_ecc/wpnginx.tk.key
[Tue May 29 09:46:46 UTC 2018] The intermediate CA cert is in  /home/ee/.acme.sh/wpnginx.tk_ecc/ca.cer
[Tue May 29 09:46:46 UTC 2018] And the full chain certs is there:  /home/ee/.acme.sh/wpnginx.tk_ecc/fullchain.cer
```

```nginx
listen 443 ssl http2;
    ssl on;
    ssl_certificate /home/ee/.acme.sh/wpnginx.tk_ecc/wpnginx.tk.cer;
    ssl_certificate_key /home/ee/.acme.sh/wpnginx.tk_ecc/wpnginx.tk.key;
    ssl_trusted_certificate /home/ee/.acme.sh/wpnginx.tk_ecc/ca.cer;
```