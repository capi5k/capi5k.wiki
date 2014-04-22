== Files hierarchy ==

```
.
├── output.rb     (for pretty outputs)
├── package.json  (package description - npm )
├── README.md     ( README.md)
├── recipe.rb     ( recipe logic, capistrano)
└── roles.rb      ( definition of the capistrano roles used in recipe.rb)
```

== recipe.rb ==

Your ```recipe.rb``` must include the 2 first lines of the following its head :

``` ruby


set :mymodule_path, "#{recipes_path}/mymodule" # define the path of the recipe
load "#{mymodule_path}/roles.rb" # each time we need to refer to the current module path, we use "#{mymodule_path}"
load "#{mymodule_path}/output.rb" # optional
```