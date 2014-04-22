Capi5k project includes 0, 1 or several modules to configure your nodes.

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