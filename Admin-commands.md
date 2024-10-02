The commands in this section are (by default) for people with Administrator permissions only. <BR>
If you want to change this, change the `admin` command's permissions in your discord server accordingly.
You can find the code for these in [this](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/blob/main/Cogs/AdminCog.py) file.
### /admin add [fact]
Use this to add a local fact to your discord server. This supports [variables](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/wiki/The-Variable-system). <BR>
Has a character and fact count limit.
### /admin edit [index] [fact]
Edits a local fact at the given index. A sneak peek of the indexes around the one you've entered is given. <BR>
The old fact is replaced with the given one. This supports [variables](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/wiki/The-Variable-system).
### /admin help
A command to dispay some basic variable related information and to redirect to the [variables](https://github.com/Casper1123/Patrick-Bateman-Discord-Bot/wiki/The-Variable-system) page.
### /admin preview [fact]
Passing a command into this shows it as how it would be displayed by Patrick when used. Useful for testing a new fact before adding it.
### /admin remove [index]
Removes the local fact at the given index.