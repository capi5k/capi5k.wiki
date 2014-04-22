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

## Testing locally

You can test your module locally without publishing it to a central repository.

(TODO)

* use npm link
