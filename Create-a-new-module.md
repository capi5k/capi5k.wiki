TODO : rewrite this with bower.


## Files hierarchy

A module contains at least the following files. 

```
.
├── package.json  (package description - npm )
├── README.md     ( README.md)
├── recipe.rb     ( recipe logic, capistrano)
└── roles.rb      ( definition of the capistrano roles used in recipe.rb)
```

### recipe.rb 

Your ```recipe.rb``` must include the 2 first lines of the following in its head :

``` ruby


set :mymodule_path, "#{recipes_path}/mymodule" # define the path of the recipe
load "#{mymodule_path}/roles.rb" # each time we need to refer to the current module path, we use "#{mymodule_path}"
```

Then all the capistrano logic has to be wrapped inside the ```:mymodule``` namespace : 

``` ruby
namespace :mymodule do
[...]
end
```

Finally all the roles used in the ```recipe.rb``` have to be externalized in the file roles.rb. This way we can override them in  specific projects.

### roles.rb

This file is responsible for defining the roles used in the ```recipe.rb``` file.
Each module is shipped with default roles which are most of the time defined from an xp5k role.

``` ruby
role :web do
  $myxp.get_deployed_nodes('web')
end
```

Usually the roles (or part of) are overriden by the project file ``` roles.rb```.

### Example - hello module

The [capi5k-hello](https://github.com/capi5k/capi5k-hello) shows you a very simple capi5k module which only update the debian packages list once the nodes have been deployed.

* recipe.rb
``` ruby
set :hello_path, "#{recipes_path}/hello"

load "#{hello_path}/roles.rb"
load "#{hello_path}/output.rb"

namespace :hello do

  desc 'Configuration'
  task :default do
    date
  end

  task :date, :roles => [:role1] do
    set :user, "root"
    run "apt-get update"
  end

end
```

* roles.rb
``` ruby
role :role1 do
  $myxp.role_with_name('role1').servers
end
```
 
* package.json
```javascript
{
  "name": "hello",
  "version": "0.0.1",
  "description": "hello module",
  "main": "recipe.rb",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/capi5k/capi5k-hello.git"
  },
  "author": "msimonin",
  "license": "BSD-2-Clause",
  "bugs": {
    "url": "https://github.com/capi5k/capi-hello/issues"
  },
  "homepage": "https://github.com/capi5k/capi5k-hello"
}
```
## Testing locally

If you walk through the [capi5k-hello](https://github.com/capi5k/capi5k-hello) module, 
you'll see other files that makes the module looks like a capi5k project (actually there is no real differences between projects and modules). 
This files are listed below : 

```
.
├── Capfile        entry point (will load deploy.rb)
├── config         contains deployment parameters aswell as xp5k reservation
├── config.rb      specific configuration (ssh keys ...)
├── Gemfile        Gemfile
├── Gemfile.lock
├── output.rb      for pretty printed output (loaded from recipe.rb)
├── package.json   
├── README.md
├── recipe.rb
└── roles.rb
```

The trick is to link this module and to add it as a dependency of itself (yes it's possible).

From the root directory of the modules : 
```
$) npm link

/home/msimonin/.nvm/v0.10.22/lib/node_modules/hello -> /home/msimonin/github/capi5k-hello
```

Then add it as dependency
```
$) npm link hello

/home/msimonin/github/capi5k-hello/node_modules/hello -> /home/msimonin/.nvm/v0.10.22/lib/node_modules/hello -> /home/msimonin/github/capi5k-hello
```

If everything went well, you should be able to run the tasks.