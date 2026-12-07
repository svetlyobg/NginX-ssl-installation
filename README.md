# Nginx SSL Installation Guide

![License](https://img.shields.io/github/license/svetlyobg/NginX-ssl-installation)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/NginX-ssl-installation)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/NginX-ssl-installation)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/NginX-ssl-installation)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/NginX-ssl-installation)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/NginX-ssl-installation)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Кратко практическо ръководство за инсталиране и подновяване на SSL/TLS сертификат на Nginx (Ubuntu / Linux) чрез OpenSSL и файлове от Certificate Authority (напр. Namecheap).

### Изисквания

- Ubuntu / Linux сървър с инсталиран **Nginx** и **OpenSSL**
- Потребител със `sudo` права
- Активен домейн и достъп до Certificate Authority (CA) за издаване и валидиране на сертификата

> Заменете `example.com` и пътя `/etc/ssl/example.com/` във всички команди по-долу с вашия домейн и директория.

### Стъпки за инсталиране / подновяване

#### 1. Проверете текущата конфигурация на Nginx

Проверете конфигурационния файл на сайта, за да видите точните пътища в `ssl_certificate` и `ssl_certificate_key`:

```console
less /etc/nginx/sites-enabled/example.com
```

Примерна SSL конфигурация в `server` блока:

```nginx
ssl_certificate     /etc/ssl/example.com/fullchain.pem;
ssl_certificate_key /etc/ssl/example.com/example.com.key;
```

#### 2. Генерирайте частен ключ (`.key`) и заявка за сертификат (`.csr`)

```console
cd ~/
openssl req -new -newkey rsa:2048 -nodes -keyout example.com.key -out example.com.csr
```

Попълнете данните при поискване (в `Common Name` въведете домейна, напр. `example.com`).

#### 3. Копирайте CSR кода и го подайте към вашия CA

```console
cat example.com.csr
```

Изходът има следния вид (копирайте целия блок заедно с `BEGIN` и `END` редовете):

```text
-----BEGIN CERTIFICATE REQUEST-----
<base64-encoded-csr-content>
-----END CERTIFICATE REQUEST-----
```

Въведете CSR в портала на вашия CA (напр. при Namecheap изберете **Any other service (cPanel, Apache, NGINX)**) и завършете валидацията на домейна (по имейл, DNS или HTTP).

#### 4. Качете издадените сертификати на сървъра

След като получите архива от CA, качете `.crt` и `.ca-bundle` файловете в домашната директория (`~/`) чрез `scp` или SFTP (напр. FileZilla):

- `example_com.crt` — вашият публичен сертификат
- `example_com.ca-bundle` — веригата от междинни и коренови сертификати на издателя

По желание проверете данните на сертификата:

```console
openssl x509 -noout -text -in ~/example_com.crt
```

#### 5. Направете резервно копие на старите файлове (при подновяване)

```console
cd /etc/ssl/example.com/
ls -la
sudo cp example.com.key example.com.key.old
sudo cp fullchain.pem fullchain.pem.old
```

#### 6. Обединете сертификата и CA веригата в един `.pem` файл

Използвайте `>` (презаписване), а не `>>` (добавяне), за да не остане стар сертификат във файла:

```console
cd ~/
cat example_com.crt example_com.ca-bundle > fullchain.pem
```

#### 7. Проверете форматирането на `.pem` файла

```console
less ~/fullchain.pem
```

Уверете се, че всички `-----BEGIN CERTIFICATE-----` и `-----END CERTIFICATE-----` редове са на отделни редове. Ако `.crt` файлът няма нов ред накрая, може да се получи слепен ред като `-----END CERTIFICATE----------BEGIN CERTIFICATE-----` — поправете го с редактор:

```console
nano ~/fullchain.pem
```

#### 8. Преместете файловете и задайте права на достъп

```console
sudo mkdir -p /etc/ssl/example.com
sudo mv ~/fullchain.pem /etc/ssl/example.com/fullchain.pem
sudo mv ~/example.com.key /etc/ssl/example.com/example.com.key
sudo chown root:root /etc/ssl/example.com/fullchain.pem /etc/ssl/example.com/example.com.key
sudo chmod 644 /etc/ssl/example.com/fullchain.pem
sudo chmod 400 /etc/ssl/example.com/example.com.key
```

#### 9. Тествайте конфигурацията и презаредете Nginx

Винаги тествайте конфигурацията преди презареждане:

```console
sudo nginx -t
sudo systemctl reload nginx
```

(При по-стари системи без `systemctl` използвайте `sudo service nginx reload` или `sudo service nginx restart`.)

### Предупреждения за сигурност

- **Пазете частния ключ (`.key`) таен** — оставете му права `400` (`root:root`), не го споделяйте и никога не го комитвайте в Git.
- **Не публикувайте реални CSR или сертификати** на клиенти в публични хранилища — в base64 съдържанието на CSR е закодирано реалното име на домейна и организацията.

### Полезни връзки

- [Namecheap: How to generate a CSR](https://www.namecheap.com/support/knowledgebase/article.aspx/467/67/how-to-generate-csr-certificate-signing-request-code)
- [Namecheap: How to install SSL certificates (Nginx)](https://www.namecheap.com/support/knowledgebase/article.aspx/795/69/how-to-install-ssl-certificates)
- [Namecheap: Installing SSL certificates (General)](https://www.namecheap.com/support/knowledgebase/article.aspx/795/14/how-to-install-ssl-certificates)

### Лиценз

Този проект се разпространява под [MIT лиценз](LICENSE).

---

## English

A concise, step-by-step guide for installing or renewing an SSL/TLS certificate on Nginx (Ubuntu / Linux) using OpenSSL and certificate files issued by a Certificate Authority (e.g., Namecheap).

### Requirements

- Ubuntu / Linux server with **Nginx** and **OpenSSL** installed
- User with `sudo` privileges
- Active domain and access to a Certificate Authority (CA) to issue and validate the certificate

> Replace `example.com` and `/etc/ssl/example.com/` in all commands below with your actual domain and certificate directory.

### Installation / Renewal Steps

#### 1. Check the current Nginx configuration

Inspect your site's Nginx config to confirm the exact `ssl_certificate` and `ssl_certificate_key` file paths:

```console
less /etc/nginx/sites-enabled/example.com
```

Example SSL directives inside the `server` block:

```nginx
ssl_certificate     /etc/ssl/example.com/fullchain.pem;
ssl_certificate_key /etc/ssl/example.com/example.com.key;
```

#### 2. Generate a private key (`.key`) and Certificate Signing Request (`.csr`)

```console
cd ~/
openssl req -new -newkey rsa:2048 -nodes -keyout example.com.key -out example.com.csr
```

Fill in the prompts when asked (enter your domain, e.g., `example.com`, for `Common Name`).

#### 3. Copy the CSR and submit it to your CA

```console
cat example.com.csr
```

Copy the entire block, including both the `BEGIN` and `END` header/footer lines:

```text
-----BEGIN CERTIFICATE REQUEST-----
<base64-encoded-csr-content>
-----END CERTIFICATE REQUEST-----
```

Paste the CSR into your CA's portal (for Namecheap, select **Any other service (cPanel, Apache, NGINX)**) and complete domain validation (email, DNS, or HTTP).

#### 4. Upload the issued certificate files to the server

Once the CA issues the certificate, upload the `.crt` and `.ca-bundle` files to your home directory (`~/`) via `scp` or SFTP (e.g., FileZilla):

- `example_com.crt` — your domain's public certificate
- `example_com.ca-bundle` — the issuer's intermediate and root certificate chain

Optionally inspect the certificate details:

```console
openssl x509 -noout -text -in ~/example_com.crt
```

#### 5. Back up existing certificate files (when renewing)

```console
cd /etc/ssl/example.com/
ls -la
sudo cp example.com.key example.com.key.old
sudo cp fullchain.pem fullchain.pem.old
```

#### 6. Combine the certificate and CA bundle into a single `.pem` chain

Use `>` (overwrite) instead of `>>` (append) so old certificate data is not left behind:

```console
cd ~/
cat example_com.crt example_com.ca-bundle > fullchain.pem
```

#### 7. Verify the `.pem` file formatting

```console
less ~/fullchain.pem
```

Confirm that every `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` line sits on its own line. If the `.crt` file lacks a trailing newline, two markers can merge into `-----END CERTIFICATE----------BEGIN CERTIFICATE-----` — fix it with a text editor:

```console
nano ~/fullchain.pem
```

#### 8. Move the files into place and restrict key permissions

```console
sudo mkdir -p /etc/ssl/example.com
sudo mv ~/fullchain.pem /etc/ssl/example.com/fullchain.pem
sudo mv ~/example.com.key /etc/ssl/example.com/example.com.key
sudo chown root:root /etc/ssl/example.com/fullchain.pem /etc/ssl/example.com/example.com.key
sudo chmod 644 /etc/ssl/example.com/fullchain.pem
sudo chmod 400 /etc/ssl/example.com/example.com.key
```

#### 9. Test Nginx configuration and reload

Always validate the configuration before reloading Nginx:

```console
sudo nginx -t
sudo systemctl reload nginx
```

(On older systems without `systemctl`, use `sudo service nginx reload` or `sudo service nginx restart`.)

### Security Warnings

- **Keep your private key (`.key`) strictly confidential** — restrict it to `chmod 400` (`root:root`), never share it, and never commit it to Git.
- **Do not publish real client CSRs or certificates** in public repositories — a CSR's base64 payload encodes the real domain and organization details.

### Useful References

- [Namecheap: How to generate a CSR](https://www.namecheap.com/support/knowledgebase/article.aspx/467/67/how-to-generate-csr-certificate-signing-request-code)
- [Namecheap: How to install SSL certificates (Nginx)](https://www.namecheap.com/support/knowledgebase/article.aspx/795/69/how-to-install-ssl-certificates)
- [Namecheap: Installing SSL certificates (General)](https://www.namecheap.com/support/knowledgebase/article.aspx/795/14/how-to-install-ssl-certificates)

### License

This project is licensed under the [MIT License](LICENSE).
