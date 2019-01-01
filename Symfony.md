## 4.X Setup

### symfony/skeleton Requirements

sudo apt-get install php-xml php-curl

### symfony/website-skeleton Requirements

sudo apt-get install php-mbstring php-zip

### Install PDO drivers

Installing php-mysql should be enough:

`sudo apt-get install php-mysql`

You will then need to ensure the module is enabled:

`sudo phpenmod pdo_mysql`

**source:** https://askubuntu.com/questions/824485/how-to-activate-php7-0-pdo-in-16-04-lts

## Tips

## Generate PDF files

https://ourcodeworld.com/articles/read/799/how-to-create-a-pdf-from-html-in-symfony-4-using-dompdf

https://github.com/dompdf/dompdf

### Manage timestamps automatically

https://stackoverflow.com/questions/17321893/automatic-values-for-updated-at-created-at-in-doctrine

### Cannot execute PHPUnit tests

If you face that kind of error: PHP Warning:  require(Composer/autoload.php): failed to open stream: No such file or directory in /usr/bin/composer on line 8

Launch this command: `curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/bin --filename=composer`

source: https://github.com/composer/composer/issues/5510#issuecomment-390588962