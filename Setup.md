Setting up is pretty straightforward:

# 1) Download and extract

[Clone the Data Meditation GitHub repository](https://github.com/xdxdVSxdxd/DataMeditation.git) to a folder in your web server's document root.
[Or you can also download the ZIP file](https://github.com/xdxdVSxdxd/DataMeditation/archive/master.zip) and unzip it.

This folder in which you will have the files will be the folder from where you will run the Data Meditations. _(refer to the documentation for your web server of choice to understand how this works. As of now we're either running instances off [NGINX](https://www.nginx.com/) and [Apache](https://httpd.apache.org/) servers)_

### requirements

you will need to have installed on your server:

* the most recent/stable version of [PHP](https://www.php.net/)
* the most recent/stable version of [MySQL](https://www.mysql.com/)

# 2) Create database and configure

Create a MySQL database and a user on the database with full access on your server. (To do it, refer to [MySQL's Documentation](https://dev.mysql.com/doc/)).

In the _API_ folder, duplicate the _dm.config.example_ and remove the _.example_ extension from it, obtaining a _dm.config_ file.

Edit it and use the information from the database and user you have just created to fill it in (ex: _[DB NAME]_ becomes your database name, _[DB USER]_ becomes the user, and so on. Remember to remove the brackets)

**IMPORTANT NOTE: remember to protect, at least in this directory, the files with a _.config_ extension, or you could compromise your server's security. On NGINX, for example, even a simple `location /API/dm.config { deny all; }` in your configuration would serve this purpose.**

Move to the _SQLModel_ folder and use the _mysql_ to access your newly created database.

At the prompt to `\. DataMeditation.sql` to run the script that creates the DB.

# 3) Done

You can continue to [Configure and Participate](Configure-and-Participate)


***

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licenza Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/InteractiveResource" property="dct:title" rel="dct:type">Data Meditations</span> di<a xmlns:cc="http://creativecommons.org/ns#" href="https://www.he-r.it/" property="cc:attributionName" rel="cc:attributionURL">HER: She Loves Data – Salvatore Iaconesi</a> è distribuito con Licenza <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0 Internazionale</a>.<br />Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="https://github.com/xdxdVSxdxd/DataMeditation" rel="dct:source">https://github.com/xdxdVSxdxd/DataMeditation</a>.<br />Permessi ulteriori rispetto alle finalità della presente licenza possono essere disponibili presso <a xmlns:cc="http://creativecommons.org/ns#" href="https://www.he-r.it/" rel="cc:morePermissions">https://www.he-r.it/</a>.