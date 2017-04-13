# Installation

  * [Download the current release](https://github.com/nasa/sitepod/archive/master.zip) (or check it out from Github) and store it on your hard disc
  * Create a directory on your web server (suggestion: /admin/sitepod) and protect it with a .htaccess file
  * Extract the archive you downloaded and copy the files to the directory created above, copy sitemap.xml and sitemap.xml.gz into the root directory of your website.
  * Make the following files writable (**chmod 0666**):
    * [/sitemap.xml](https://github.com/nasa/sitepod/blob/master/sitemap.xml) (- or /sitemap.xml.gz for compressed sitemap)
    * [/sitemap.txt](https://github.com/nasa/sitepod/blob/master/sitemap.txt) (if you would like to write txt sitemaps files)
    * [settings/settings.inc.php](https://github.com/nasa/sitepod/blob/master/settings/settings.inc.php) (to store your settings)
    * [settings/files.inc.php](https://github.com/nasa/sitepod/blob/master/settings/files.inc.php) – (store information about generated sitemap; only useful for small websites)

...That’s it, you can now proceed [using the sitemap generator](https://github.com/nasa/sitepod/wiki/Setup-and-Usage).