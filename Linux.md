#manualPage 
## Name ---- **what is the thing?**
## SYNOPSIS --- **What shape does the command have**
- Square brackets []  means optional
- Vertical bar |  means choose one    (e.g `-a|-b`)
- Ellipsis `File...` means repeatable (e.g `rm a.txt b.txt c.txt`)
## Description --- **How does it actually work?**
	-This section explains:

	-what the command does
	 how it behaves
	 important concepts
	>[!NOTE] Theory Chapter
	>Think of DESCRIPTION as the theory chapter.
## Configuration --- **Can I change its default behaviour?**
Some programs read configuration files (e.g `~/.gitconfig` for Git)
- The Configuration section explains:
	- configuration files
	-  environment settings
	-  startup behaviour


#redirectionInLinux
## FileDescriptors
	stdin (0) 
	stdout (1)
	stderr (2)
## > --- save output to a file
	`ls > content.txt`  or `ls 1> content.txt`   
## >> --- append output to a file
## < --- read input from a file
## 2> --- redirect error messages
## | --- send the output from one program as input to another program. Also known as Piping

## grep --- Print lines that match patterns
`echo "I love you" | grep love
`I love you`
## sed --- Filtering info
```
sed "s/oldword/newword/g"
```

`s/` - substitute  
`oldword` - the word to replace  
`newword` - the replacement for `oldword`  
`/g` - global (search for all occurrences of the pattern)

#fileglobbing 
**All the wildcards are here. It's easier show than explain**
## `*`
be careful the `*` matches any part of the filename except for `/` or a leading `.` character
	`hacker@dojo:~$ touch file_a`
	`hacker@dojo:~$ touch file_b`
	`hacker@dojo:~$ touch file_c`
	`hacker@dojo:~$ ls file_a file_b file_c`
	`hacker@dojo:~$ echo Look: file_*`
	`Look: file_a file_b file_c`
	`hacker@dojo:~$ echo ONE: /ho*/*ck*` 
	`ONE: /home/hacker`
	`hacker@dojo:~$ echo TWO: /*/hacker` 
	`TWO: /home/hacker` 
	`hacker@dojo:~$ echo THREE: ../*` 
	`THREE: ../hacker`
## `?`
the shell will treat it as a **single-character** wildcard
`hacker@dojo:~$ touch file_a`
`hacker@dojo:~$ touch file_b` 
`hacker@dojo:~$ touch file_cc` 
`hacker@dojo:~$ ls file_a file_b file_cc` 
`hacker@dojo:~$ echo Look: file_?` 
`Look: file_a file_b` 
`hacker@dojo:~$ echo Look: file_??`
`Look: file_cc`
## []
`[]` is a wildcard for some subset of potential characters, specified within the brackets. For example, `[xyz]` will match the character `x`, `y`, or `z`. For example:
`hacker@dojo:~$ touch file_a 
`hacker@dojo:~$ touch file_b 
`hacker@dojo:~$ touch file_c 
`hacker@dojo:~$ ls file_a file_b file_c 
`hacker@dojo:~$ echo Look: file_[ab] 
`Look: file_a file_b
## >&
The shell has a `>&` operator, which redirects a file descriptor _to another file descriptor_. This means that we can have a two-step process to `grep` through errors: first, we redirect standard error to standard output (`2>& 1`)
`printError > error.log 2>&1`


