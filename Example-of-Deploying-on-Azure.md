Deploying from zip, because I encountered this bug: https://github.com/microsoft/Oryx/issues/1100

if previously deployed to, might want to delete in home/site wwwroot and repository incase there's some permission issue or something 

### azure portal console:
* clone the repo and 
cd into the repo
```
zip ../deploy.zip -qr . -x ".git**" -x ".env*" -x ".vscode**" -x "node_modules**" -x "*.publishsettings" -x "storage/framework/cache/**" -x "storage/framework/sessions/**" -x "storage/framework/views/**" -x "storage/logs/**" 
az webapp deploy --resource-group sneeze --name sneeze-laravel9 --src-path ../deploy.zip
```

### ssh:

```
echo 'alias composer="php -d allow_url_fopen=On ${HOME}/composer.phar"' >> ~/.bashrc
source ~/.bashrc
cd ~
curl -k -O https://getcomposer.org/installer
php -d allow_url_fopen=On installer
cd /home/site/wwwroot
composer update
curl https://raw.githubusercontent.com/Dark-Web-Crusaders/konyvtari-rendszer/main/.env.sneeze-laravel9 -o .env
```
if database changes:
```
php artisan migrate:reset
php artisan migrate
php artisan db:seed
```
