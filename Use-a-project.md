## Installation

Download the skeleton of a project. It can be achieve by downloading the tarball / zip or cloning the repository ```capi5k-init```.

tarball : 
```
$) wget https://github.com/capi5k/capi5k-init/tarball/master
```

zipfile :
``` 
$) https://github.com/capi5k/capi5k-init/zibball/master
````

alternatively clone the repo : 
```
$) git clone https://github.com/capi5k/capi5k-init.git 
```

Inside the repository, install the gem dependencies.

First the needed gems, we assume that bundle is installed. We encourage to use rvm or rbenv to manage your ruby environment.

``` 
$)cd capi5k-init
```

```
$)bundle install
[...]
Using term-ansicolor (1.3.0)
Using xp5k (0.0.5) from https://github.com/msimonin/xp5k.git (at redeploy)
Using bundler (1.5.3)
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.

```

Then install the needed modules for the project, we assume that ``` npm ``` (node package manager) is installed. 
The following will install all the dependencies specified in the file ```package.json```.

```
$) npm install
```

You're done with the installation.

## Setup


Change the ```config.rb``` file accordingly to your parameters.

Note that with the gateway set, you will run the scripts directly from your local computer.

## Usage


Check the available tasks : 
```
$)cap -T

cap automatic # Automatic deployment
cap clean     # Remove all running jobs
cap deploy    # Deploy with Kadeploy
cap describe  # Describe the cluster
cap invoke    # Invoke a single command on the remote servers.
cap shell     # Begin an interactive Capistrano session.
cap submit    # Submit jobs
```
* automatic is defined in Capfile
* clean is an xp5k common task, see ```config/deploy/xp5k_common_tasks.rb``` loaded from ```config/deploy/xp5k.rb``` 
* deploy is an xp5k common task  
* describe is an xp5k common task
* invoke is capistrano built-in task
* invoke is capistrano built-in task
* deploy is an xp5k common task


