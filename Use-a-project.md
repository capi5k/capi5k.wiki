Before going through this tutorial, be sure to have read the [Getting started section](http://capi5k.github.io/capi5k/).

# Add dependencies to your project

Open ```bower.json``` and add your dependencies, for instance : 

```
  "dependencies": {
    "capi5k-hadoop": "https://github.com/capi5k/capi5k-hadoop/tarball/master" 
   }  
```

## Install the dependencies

We assume that ``` xpm ``` (eXPerience Manager) is installed. 
The following will install all the dependencies specified in the file ```bower.json```.

```
$) xpm install
```

Note : ``` xpm ``` is a wrapper to *bower*.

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

You can now used them, for instance ```cap hadoop``` will install hadoop on the nodes.
