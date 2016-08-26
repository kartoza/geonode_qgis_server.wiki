## QGIS Server and the plugin OTF-Project
* QGIS Server  
```
echo 'deb http://qgis.org/debian xenial main' >> /etc/apt/sources.list 
apt-get update
apt-get install qgis-server python-qgis libapache2-mod-fcgid
```
I got this problem with libapache2-mod-fcgid: 
```
perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
        LANGUAGE = "en_ZA:en",
        LC_ALL = (unset),
        LC_TIME = "fr_FR.UTF-8",
        LC_MONETARY = "fr_FR.UTF-8",
        LC_ADDRESS = "fr_FR.UTF-8",
        LC_TELEPHONE = "fr_FR.UTF-8",
        LC_NAME = "fr_FR.UTF-8",
        LC_MEASUREMENT = "fr_FR.UTF-8",
        LC_IDENTIFICATION = "fr_FR.UTF-8",
        LC_NUMERIC = "fr_FR.UTF-8",
        LC_PAPER = "fr_FR.UTF-8",
        LANG = "en_ZA.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to a fallback locale ("en_ZA.UTF-8").
locale: Cannot set LC_ALL to default locale: No such file or directory
```
So to fix this problem :  
`export LC_ALL="C"`  
Maybe : 
```
export LC_ALL="en_US.UTF-8"
export LC_CTYPE="en_US.UTF-8"
sudo dpkg-reconfigure locales
```


* Let's configure Apache for QGIS Server
```
a2enmod fcgid
a2enconf serve-cgi-bin 
```

* OTF Project, a plugin for QGIS Server  
```
sudo mkdir -p /opt/qgis-server/plugins
cd /opt/qgis-server/plugins
git clone https://github.com/kartoza/otf-project.git
cd otf-project/ && git checkout 0a44fa4ccc40a5645af7d4349c63b9bb2f995595 && cd ..
```
Edit Apache, this is just a test configuration **as we will override these settings later with django**:
`vim /etc/apache2/sites-available/001-qgis-server.conf`  

Copy/paste with changing directory (check the other apache config below)
```
<VirtualHost *:80>
  ServerAdmin webmaster@localhost
  DocumentRoot /var/www/html

  ErrorLog ${APACHE_LOG_DIR}/qgis-server-error.log
  CustomLog ${APACHE_LOG_DIR}/qgis-server-access.log combined

  FcgidIOTimeout 120
  FcgidInitialEnv LC_ALL "en_US.UTF-8"
  FcgidInitialEnv PYTHONIOENCODING UTF-8
  FcgidInitialEnv LANG "en_US.UTF-8"
  FcgidInitialEnv QGIS_DEBUG 1
  FcgidInitialEnv QGIS_SERVER_LOG_FILE /tmp/qgis-000.log
  FcgidInitialEnv QGIS_SERVER_LOG_LEVEL 0
  FcgidInitialEnv QGIS_PLUGINPATH "/opt/qgis-server/plugins"

  ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
  <Directory "/usr/lib/cgi-bin">
      AllowOverride All
      Options +ExecCGI -MultiViews +FollowSymLinks
      # for apache2 > 2.4
      Require all granted
      #Allow from all
  </Directory>
 </VirtualHost>
```  
```
a2dissite 000-default
a2ensite 001-qgis-server
service apache2 restart
```

* Checking that QGIS Server is running : 
`http://humanitarian.kartoza.com/cgi-bin/qgis_mapserv.fcgi` should give : 
```
<ServiceExceptionReport version="1.3.0"><ServiceException code="Service configuration error">Service unknown or unsupported</ServiceException></ServiceExceptionReport>
```
* Checking that OTF plugin is working in QGIS :
`http://humanitarian.kartoza.com/cgi-bin/qgis_mapserv.fcgi?SERVICE=MAPCOMPOSITION` should give : 
`PROJECT is missing.`


## GeoNode QGIS Server
Usage:

1. Add `'geonode_qgis_server'` and comment out `geoserver` in GEONODE_APPS in settings.
2. Install geonode_qgis_server app by using pip
3. Copy local_settings.py.qgis.sample to local_settings.py in geonode project, update to your preference (especially the QGIS Server Config part to choose the directories)
4. Run `paver run_django`
