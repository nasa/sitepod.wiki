# Download

First create a directory on your web server (suggestion: ${webserver}/admin/sitepod) and protect it with a **.htaccess** file, then 
```
$ cd ${webserver}/admin/sitepod
```
then either...

## Obtain the (master) source code
[Download the current release](https://github.com/nasa/sitepod/archive/master.zip) (or check it out from Github) into the sitepod directory you created above,

OR...

## Use the Composer PHP Package Manager
```
$ composer require nasa/sitepod
```
Either way, once you have the software locally, you then can install it.

# Installation

 * run ```composer dump-autoload```, this generates a **vendor** folder with the dependencies and the autoloading files into the project root folder. 
 * Copy **sitemap.xml** and **sitemap.xml.gz** into the root directory of your website.

... that’s it, you can now proceed [using the sitemap generator](https://github.com/nasa/sitepod/wiki/Setup-and-Usage).