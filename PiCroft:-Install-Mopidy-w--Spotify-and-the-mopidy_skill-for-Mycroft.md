(These instructions are for for picroft 0.8.17):

First add the mopidy apt key
```
wget -q -O - https://apt.mopidy.com/mopidy.gpg | sudo apt-key add -
```
Then add the mopidy repos to your system:
```
sudo wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list
```

Now install these packages:
```
sudo apt-get update && sudo apt-get install -y  python-spotify libffi-dev mopidy-spotify mopidy-podcast apache2 php5-curl php5-sqlite imagemagick libapache2-mod-php5 php5-json php5-mysql  mysql-server
```

Go authenticate spotify at https://www.mopidy.com/authenticate/#spotify

Then Edit */etc/mopidy/mopidy.conf* and add:
```
[spotify]
username = alice
password = secret
client_id = ... client_id value you got from mopidy.com ...
client_secret = ... client_secret value you got from mopidy.com ...

[spotify_web]
client_id = ... client_id value you got from mopidy.com ...
client_secret = ... client_secret value you got from mopidy.com ...
```

edit /etc/dphys-swapfile
```
CONF_SWAPSIZE=200
```

### (optional) install rompr
```
cd ~
git clone https://github.com/cyrilix/rompr.git
sudo mv rompr /var/www/
cd /var/www/rompr
sudo chown -R www-data albumart
sudo chown -R www-data prefs
sudo a2enmod expires
sudo a2enmod headers
sudo a2enmod deflate
sudo a2enmod php5
```

edit  apache_conf.d/Apache2.4/rompr.conf
```
:%s#/PATH-TO-ROMPR#/var/www/rompr#g
````

Then link the config into place
```
sudo ln -s /var/www/rompr/apache_conf.d/Apache2.4/rompr.conf /etc/apache2/conf-enabled/
```

enable services at boot
```
sudo systemctl enable mopidy
sudo systemctl enable apache2
sudo systemctl enable mysql
```

Install the mopidy skill for mycroft:
```
sudo msm install https://github.com/forslund/mopidy_skill.git
```

(optionally) add this to /etc/mycroft/mycroft.con, inside the main curl braces.  Note http://127.0.0.1:6680 is the default:
```
"Mopidy Skill": {
           "mopidy_url": "http://127.0.0.1:6680"
     }
```

and reboot
```
sudo reboot
```

You should now be able to access the mopidy skill.  Say ```play hello nasty on spotify```.  If you installed rompr, you should be able to access it at (substitute your raspberry pi IP): http://192.168.0.100/rompr