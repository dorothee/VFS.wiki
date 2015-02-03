### General description
The Virtual File System is a virtual implementation of the basic operations on the files and folders. It is structured as a tree in which the _root_ of the tree is the `/root` folder in the file system, the _nodes_ are `directories` and the _leaves_ are the `files`

![](https://github.com/dorothee/VFS/blob/master/images/vfs_diag.png)

The commands the VFS supports are: 
* `read file`  
* `write file`
* `create file`
* `create directory` 
* `delete file`
* `delete directory`
* `execute file`
* `ls directory`

VFS receives instructions in the following format:
    `<command> <type> <name> [content]`
in which:
* `<command>` is the operation that has to be executed on the file; this can be one of supported commands mentioned above;
* `<type>` can be root, directory or file
* `<name>` is the name of the file or directory
* `[content]` is optional -- it is used to write the content in the file

The program waits for instructions from the command line. For example:
     
```
     > create directory /root/music
     $ "Directory music created"

     > create file /root/music/a.mp3
     $ "File /root/music/a.mp3 created"

     > write /root/music/a.mp3 "bla bla bla"
     $ "wrote 'bla bla bla' on file /root/music/a.mp3"

     > read /root/music/a.mp3
     $ 'bla bla bla'
```

If the program receives a command which is not supported on the `<type>` it should print out an error message.

The program exits when receives command `exit`.

***
### Implementation

For the implementation, I defined several interfaces and classes. Use them to implement the functionality.

**`IEntry`** 

The classes `Root`, `Directory` and `File` will extend the `IEntry` interface.
`IEntry` contains the following fields:
* `name` (`String`)
* `type` (`enum` Type)

A File should contains also

* `content` (`String`), if it is a `File` type

**`ICommand`**

`ICommand` interface is used for the implementation of the commands of the VFS. 
Define a class `FileCommand` to implemented the functions from the interface.

**`Node`**

The class `Node` is used to implement the tree structure and contains the following fields:
* `IEntry nodeEntry`
* `List<Node> children`


### Task 1
Create in the class called `Main` the `main` method that waits for a `String` from the console in a continous loop; the received String contains multiple words; the program trims the String and outputs word by word on separated lines.

For example:

```
     > word1 word2 word3
```

Prints out

```
     $ word1
     $ word2
     $ word3
```

Program exists when reading the word `exit`.

### Resources
[Read text from the command line](http://alvinalexander.com/java/edu/pj/pj010005)

[Splitting a String in Java](http://stackoverflow.com/questions/7899525/how-to-split-a-string-by-space)


### Task 2 - Implementation of Tree Structure

**_Tree Structure_**

In computer science, a tree is a widely used abstract data type (ADT) or data structure implementing this ADT that simulates a hierarchical tree structure, with a root value and subtrees of children, represented as a set of linked nodes.

![](https://github.com/dorothee/VFS/blob/master/images/Tree_diag.png)

**_Tasks_**

* Extend the implementation in the first task to receive continuously commands from the console;
* Stop the program when receiving `exit` 
* Parse the command and check if the received command is valid (one from the list)
* Extract the information from the command: 
   - the type (`create`/`delete`/`write`/etc) 
   - the nodes given in the path 
   - the content
  
 For example if receiving 

```
 > create file /root/music/a.mp3
```
* Then
   - the command is `create` 
   - path has 2 nodes (`root` and `music`) 
   - the `node` that needs to be inserted is a file with the name `a.mp3`

* Define the classes 
    - `Root`, `Directory` and `File` that will implement the `IEntry` interface
* Define your interface `ICommand` with the prototype functions on the files and then define the class `FileCommand` that will implement the interface 

* Implement the functions:
   - `create file` - insert a new node (File type)
   - `create directory` - insert a new node (Directory type)
   - `delete file` - delete a node 
   - `delete directory` - delete a node 

### Resources
[Tree Structure on Wiki](http://en.wikipedia.org/wiki/Tree_%28data_structure%29)

[Depth first search](http://en.wikipedia.org/wiki/Depth-first_search)

[Breadth first search](http://en.wikipedia.org/wiki/Breadth-first_search)

