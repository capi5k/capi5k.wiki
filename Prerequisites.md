Prerequisites
=============

* ruby environment. Use rvm or rbenv and bundler,
* restfully installed and configured
* xpm installed and configured
* bower installed (can be skipped at the first place)

## From scratch (rvm setup)

* Install rvm : http://rvm.io/rvm/install with at least one ruby version (eg : 1.9.x, 2.1.x)
* Install bundler : ```gem install bundler```
* Configure restfully (which will be installed by bundler later) : 

```
$) cat ~/.restfully/api.grid5000.fr.yml 
base_uri: https://api.grid5000.fr/3.0
username: "###"
password: "###"
```
* Finally install xpm : ```gem install xpm```

and configure the connection parameters in ```~/.xpm/connection.rb``` :

```ruby
# Fill it with your g5k login
set :g5k_user, "msimonin"
# gateway
set :gateway, "#{g5k_user}@access.grid5000.fr"
# # This key will used to access the gateway and nodes
ssh_options[:keys]= [File.join(ENV["HOME"], ".ssh", "id_rsa")]
# # This key will be installed on nodes
set :ssh_public,  File.join(ENV["HOME"], ".ssh", "id_rsa.pub")
```

You should now be able to go through the [Quick start](http://capi5k.github.io/capi5k/)

## Complete setup

> can be skipped if you don't use capi5k modules

For the complete setup, you will need to install bower as module dependency manager : 

* Install bower
 * If you have nodejs installed : ```npm install -g bower````
 * If not, install npm : https://github.com/creationix/nvm with at least one nodejs version (eg : 0.10.26 )