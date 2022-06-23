# Set up UltiScape for Development

1. Put it somewhere in a directory that can be accessed via HTTPS that has access to PHP, Nodejs and can understand .htaccess files (LAMP stack)
2. Make sure you have an SQL server running
3. Go to `/install.php` in your browser
4. Follow the on-screen prompts

## Info on config files

### ./config/mainConfig

Contains the main settings for the site, as well as the SQL login credentials

### ./config/cryptoKey

Contains the key that is used to decrypt all the encrypted data in the SQL database

### ./config/popups

Contains all the messages displayed in popups, in HTML

**Don't edit the `./lib/config` files unless you are developing them. These are the files that are copied when installing UltiScape and will not change any actual settings.**