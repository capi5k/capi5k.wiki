Prerequisites
=============

* ruby environment. Use rvm or rbenv and bundler.
* npm : nodejs package manager is used to manage modules dependencies
* restfully configured : 

```
$) cat ~/.restfully/api.grid5000.fr.yml 
base_uri: https://api.grid5000.fr/3.0
username: "###"
password: "###"
```

## From scratch (rvm setup)

* Install rvm : http://rvm.io/rvm/install with at least one ruby version (eg : 1.9.x, 2.1.x)
* Install bower
 * If you have nodejs installed : ```npm install -g bower````
 * If not, install npm : https://github.com/creationix/nvm with at least one nodejs version (eg : 0.10.26 )
* Install bundler : ```gem install bundler```
* Configure restfully (which will be installed by bundler later) : 

```
$) cat ~/.restfully/api.grid5000.fr.yml 
base_uri: https://api.grid5000.fr/3.0
username: "###"
password: "###"
```
* Finally install xpm : ```gem install xpm```

You should now be able to go through the [Getting started](Getting-started)