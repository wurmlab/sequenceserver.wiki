If you would like to deploy BLAST as part of a standard website, and have it show up as a normal webdirectory, SequenceServer can be deployed on Apache or Nginx with Phusion Passenger&trade; (a.k.a mod_rails or mod_rack).

## Setting up Phusion Passenger&trade;

### Install `passenger` gem

    gem install passenger

### Install passenger module for Apache/Nginx module

    # for apache2
    passenger-install-apache2-module
    
    # for nginx
    passenger-install-nginx-module

Follow instructions on screen. The installer will let you know of any missing software that is required to setup passenger, and also how to install them. Towards the end of installation, after the installer has finished building modules corresponding to your webserver, it will ask you to edit your webserver configuration files and some lines, so that your webserver knows how to load `passenger`.

#### Apache

For Apache, you can do something like this:

1. Create a new file called `passenger.load` in `/etc/apache2/mods-available`, and add the lines there.
2. Run `a2enmod passenger`. This will ask you to restart apache2 with instructions on how to do the same. On my machine, I had to run `/etc/init.d/apache2 restart`

#### Nginx

TODO

## Deploying Sequence Server

### Root URI

Like, antgenomes.org or localhost.

#### Apache

```apache
<VirtualHost *:80>
        ServerName localhost
        DocumentRoot /home/yeban/src/sequenceserver/public
        <Directory /home/yeban/src/sequenceserver/public>
                Allow from all
                Options -MultiViews
        </Directory>
</VirtualHost>
```

#### Nginx

TODO

### Sub URI

Like, antgenomes.org/blast or localhost/sequenceserver.

#### Apache
```apache
<VirtualHost *:80>
	ServerName localhost
	DocumentRoot /var/www/
	<Directory /var/www>
		Allow from all
	</Directory>

	RackBaseURI /sequenceserver
	<Directory /var/www/sequenceserver>
		Options -MultiViews
	</Directory>
</VirtualHost>
```

#### Nginx

TODO