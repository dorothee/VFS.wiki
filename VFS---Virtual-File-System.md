### General description
The Virtual File System is a virtual implementation of the basic operations on the files and folders. It is structured as a tree in which the _root_ of the tree is the `/root` folder in the file system, the _nodes_ are `directories` and the _leaves_ are the `files`

![](https://github.com/dorothee/VFS/blob/master/images/vfs_diag.png)

The commands the VFS supports are: 
* `read file`  
* `write file`
* `create file`
* `create directory` 
* `create file`
* `delete file`
* `delete directory`
* `execute file`
* `ls directory`

The `INode` is the super-class for the file objects and contains the fields:
* `name` (`String`)
* `type` (`enum` Type)
* `content` (`String`), if it is a `File` type

The classes `Root`, `Directory` and `File` will extend the `INode` class.

The commands of the VFS are defined in the interface `ICommand` and implemented in the class `FileCommand`.
VFS receives instructions in the following format:
    `<command> <type> <name> [content]`
in which:
* `<command>` is the operation that has to be executed on the file; this can be one of supported commands mentioned above;
* `<type>` can be root, directory or file
* `<name>` is the name of the file or directory
* `[content]` is optional -- it is used to write the content in the file
For example:
     ```
     > create directory /root/music
     $ "Directory music created"
     $ create file /root/music/a.mp3
     > "File /root/music/a.mp3 created"
     $ "bla bla bla on file /root/music/a.mp3"
     ```
If the program receives a command which is not supported on the `<type>` it should print out an error message.

For example:


The program waits for instructions from the command line.

### Task 1

