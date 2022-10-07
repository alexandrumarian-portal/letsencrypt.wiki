*** Step 1 – Installing Certbot\**
`sudo snap install --classic certbot `

*** Step 2 – Generate SSL Certificate with Certbot**

* No Web Server Running\
`sudo certbot certonly --standalone `\
`sudo certbot certonly --standalone -d example.com --staple-ocsp -m me@example.com --agree-tos`  

* Certbot with Apache\
`sudo certbot --apache `

* Certbot with Nginx\
`sudo certbot --nginx -d example.com -d www.example.com `

* Some Other Web Server Running\
`sudo certbot certonly --webroot `\
`sudo certbot certonly --webroot -w /var/www/html -d example.com -d www.example.com `

*** Step 3 – View Certificate Files\**
`ls -l /etc/letsencrypt/live/example.com/ `


*** How to Renew Let’s Encrypt SSL\**
`sudo certbot renew --dry-run `\
`sudo certbot renew `

*** Delete a Let’s Encrypt SSL Certificate**
`sudo certbot delete `\
`sudo certbot delete --cert-name example.com`



