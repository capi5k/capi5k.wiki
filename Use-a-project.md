# Installation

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

# Add dependencies to your project

Open ```package.json``` and add your dependencies, for instance : 

```
  "dependencies": {
    "hadoop": "https://github.com/capi5k/capi5k-hadoop/tarball/master" 
   }  
```

## Install the dependencies

We assume that ``` npm ``` (node package manager) is installed. 
The following will install all the dependencies specified in the file ```package.json```.

```
$) npm install
```

Running again ``` cap -T `` will show new tasks added to your project : 

```
cap automatic                    # Automatic deployment
cap clean                        # Remove all running jobs
cap deploy                       # Deploy with Kadeploy
cap describe                     # Describe the cluster
cap hadoop                       # Install hadoop on nodes
cap hadoop:cluster:format_hdfs   # Format the cluster
cap hadoop:cluster:start         # Start the cluster
cap hadoop:cluster:status        # Status of the cluster
cap hadoop:cluster:stop          # Stop the cluster
cap hadoop:configure             # configure nodes
cap hadoop:configure:core_site   # configure core-site.xml
cap hadoop:configure:mapred_site # configure mapred-site.xml
cap hadoop:configure:topology    # create the topology of the cluster
cap hadoop:prepare               # Prepare nodes
cap hadoop:prepare:install       # Download tarball
cap hadoop:prepare:packages      # Install extra pacakges
cap hadoop:prepare:permissions   # Give msimonin permission to deploy hadoop
cap invoke                       # Invoke a single command on the remote servers.
cap shell                        # Begin an interactive Capistrano session.
cap submit                       # Submit jobs
``` 