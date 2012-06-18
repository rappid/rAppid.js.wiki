# Command Line Interface

rAppid.js ships with a command-line interface, which is automatically available if you install rAppid.js globally using npm.

```
npm install -d -g rAppid.js
```

## Invoke 

Invoke the rappidjs command from your command-line by simply type `rappidjs`.

If you haven't installed rAppid.js using npm and want to use the command-line interface execute 

```
node your/path/to/rAppid.js/bin/rappidjs
```


## Commands

The list of available commands is shown you just execute `rappidjs`.

```
rappidjs <command>
Commands:
   config
   create
   export
   help
   init
   install
   interactive
   optimize
   postinstall

For command usage: rappidjs help <command>
```

Each command comes with an argument list and description, which is shown by using the help command

```rappidjs help <command>```