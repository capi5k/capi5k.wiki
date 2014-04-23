Capi5k project includes 0, 1 or several modules to configure your nodes.


## Where to start

At the moment, the best way to get started is to clone an existing project and makes your changes to it.
You can have a look to the [capi5k](https://github.com/capi5k/capi5k) repository and go through the different branches.

## Files hierarchy

A project contains at least the following files : 

```
.
├── Capfile        entry point of the project
├── config         contains configuration aswell as xp5k reservation
├── config.rb      specific configuration (ssh keys ...)
├── Gemfile        describe the gem needed for the project (at least xp5k, capistrano ...)
├── Gemfile.lock
├── package.json   package description aswell as a list of dependent xp5k modules.
├── README.md      How to use the project

```
### Project dependencies

Your project dependencies must go to the corresponding section in the ```package.json```.

Then run ``` npm install ``` to download your dependencies.

### The Capfile of a project

This is the place for customizing your deployment. You can
* chain the modules you have imported,
* add your own tasks and chain them to existing ones
* or even override predefined tasks.

### Define your roles

You can concatenate all the ```roles.rb``` of your imported modules in a file ```roles.rb``` in the root of your project and adapt them to your deployment.



