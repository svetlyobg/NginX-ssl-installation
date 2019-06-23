# NginX-ssl-instalaltion

```console
cd /etc/ssl <!--- папката със сертификатите -->
ls
cd certs
ls
cd ..
cd private/
su
sudo su
exit
sudo su
exit
ls
sudo ls
ls
sudo su
exit
sudo su
exit
sudo su
exit
sudo su
exit
pws
pwd
ls
exit
cd /etc/nginx/sites-
cd /etc/nginx/sites-enabled/
ls
nano``` **_EXAMPLE.COM-** 
```console
cd /etc/certs
cd /etc/ssl/certs
ls
openssl x509 -noout -in example.crt 
openssl x509 -noout -text -in example.crt 
cd ~/
openssl req -new -newkey rsa:2048 -nodes -keyout example_new.key -out example_new.csr
ls
less example_new.csr 
ls
cat www_example_com.crt www_example_com.ca-bundle 
cat www_example_com.crt www_example_com.ca-bundle >> example_new.crt
nano example_new.crt 
cd /etc/ssl
ls
less /etc/nginx/sites-enabled/example.com 
cd ~/
sudo su
ls
rm example_new.key
exit
exit
```
https://www.namecheap.com/support/knowledgebase/article.aspx/467/67/how-to-generate-csr-certificate-signing-request-code

https://www.namecheap.com/support/knowledgebase/article.aspx/795/14/how-to-install-ssl-certificates

https://www.namecheap.com/support/knowledgebase/article.aspx/795/69/how-to-install-ssl-certificates

https://www.namecheap.com/support/knowledgebase/article.aspx/9423/33/installing-a-ssl-certificate-on-apache
