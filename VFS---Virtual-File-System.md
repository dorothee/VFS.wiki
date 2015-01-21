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


