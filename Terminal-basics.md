Terminal can be used to interact with files and programs on your computer in a text based way. You can open the terminal window by:

* **Windows:** Click Start. Scroll down and expand the _Windows System_ folder. Click _Command Prompt._
* **Mac:** Press <kbd>⌘</kbd> + <kbd>Space</kbd> to open spotlight search, and type terminal and press enter.
* **Ubuntu:** Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>t</kbd>

In a terminal window one can write commands, and the line following the command shows the output. For example, if you type `date`

```console
date
```

and press enter, the output is the date and time. It is useful to know some few
terminal commands:

### pwd 
The current directory, also known as working directory, is where you are.
This is equivalent to having a window open and viewing the files. In terminal you can find your working directory by typing:

```console
pwd
```
which stands for _print working directory_.

### ls
To list the files and directories at your current working directory, type

```console
ls
```
which stands for _list files_.


### mkdir
In order to make a new folder i your current directory, you can type _mkdir_
(make directory) followed by the name you choose for the new folder, in this
case "test":

```console
mkdir test
```

### rmdir
A folder can be removed using _rmdir_ (remove directory) if the folder is
empty, else use _rm -r_:

```console
rm -r
```

### cd
You can go to another directory with _cd_ (change directory). If for example
your current directory is "dir1" and a folder name "dir2" is in this directory
and you want to go to "dir2" directory, you can type

```console
cd dir2
```

If you want go back to "dir1" from "dir2" you simply type:

```console
cd ..
```

### touch
An empty file is created by typing:

```console
touch file
```

In this case a new file with "file" is created in the working directory. Note
that if you want to make a specific type of file you can just add extension to
the name; .tex,.py, .m etc..


### rm
A file can be removed using "rm" (remove):

```console
rm name_of_file
```

### mv
In order to move files from one directory to another, type

```console
mv <name_of_file> <destination>
```

In this case "destination" should be changed with destination’s path. For
example if your working directory is "dir1", containing a directory "dir2"
and a file "test", and you want to move "test" to "dir2", you should type:

```console
mv test dir2
```

### cp
To copy files, type:

```console
cp name_of_file destination
```
To copy folders you need to type "cp -r" 




