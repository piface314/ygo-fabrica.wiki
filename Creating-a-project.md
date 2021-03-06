The first concept you'll get to know with YGOFabrica is a _project_. A project is simply a folder with a specific structure that YGOFabrica understands and uses in its various commands. Since this tool is targeted at custom card makers, you can organize each collection of your related custom cards in a different project.

However, you don't have to create that folder structure on your own; YGOFabrica has a specific command for that, which is `ygofab new`:
***
<img src="https://raw.githubusercontent.com/piface314/ygo-fabrica/master/docs/logo-simple.png" align="left" width="80px">

```
$ ygofab new <project-name>
```
Creates a project folder structure under `<project-name>`
***

After running this command, a new folder is created inside the current directory, with the name you provide in `<project-name>`, and, under that folder, the following files and folders are also created, which is the previously mentioned _project structure_:

- `<project-name>/artwork`
- `<project-name>/expansions`
- `<project-name>/expansions/<project-name>.cdb`
- `<project-name>/pics`
- `<project-name>/script`
- `<project-name>/config.toml`

Now, you should `cd` into your project to use other commands, since they only work when you are inside a project folder:
```
$ cd <project-name>
```