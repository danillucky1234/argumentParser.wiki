## Table of Contents
* [Installation](#installation)
* [Building](#building)
* [Uninstalling](#uninstalling)

<a name="installation"></a>
## Installation
1. Go to work directory and if you haven't yet initialized a git repo, use the command: `git init`
2. After initialize add [this](https://github.com/danillucky1234/argumentParser) repo as submodule:  
`git submodule add git@github.com:danillucky1234/argumentParser.git`
3. Check `git status` and if you see two new unstaged files: `.gitmodules` and `argumentParser`, it means that everything is okay.
4. Commit the changes:  
`git add .gitmodules argumentPraser`  
`git commit -m "Added argumentParser submodule"`
5. Add these three files to your precompiled header file:
```C++
#include "argumentParser/argument.h"
#include "argumentParser/argumentParser.h"
#include "argumentParser/exception.h"
```

<a name="building"></a>
## Building
When you compile you project using [gcc](https://gcc.gnu.org/onlinedocs/) just add `argumentParser/argument*.cpp`. For example, you just started your project, added [argumentParser](https://github.com/danillucky1234/argumentParser) as submodule to your project and your tree of files looks like:
```
.
├── argumentParser
│   ├── argument.cpp
│   ├── argument.h
│   ├── argumentParser.cpp
│   ├── argumentParser.h
│   ├── example.cpp
│   ├── exception.h
│   ├── .git
│   ├── README.md
│   └── stdafx.h
├── .git
│   ├── branches
│   ├── COMMIT_EDITMSG
│   ├── config
│   ├── description
│   ├── HEAD
│   ├── hooks
│   ├── index
│   ├── info
│   ├── logs
│   ├── modules
│   ├── objects
│   └── refs
├── .gitmodules
└── main.cpp
```
That's fine, but how to compile it?  
In the work directory put:  
`g++ main.cpp argumentParser/argument*.cpp -o myBeautifulProject` and compiler create new executable file for you.

<a name="uninstalling"></a>
## Uninstalling
1. To remove the entry in .gitmodules and remove the submodule directory located at path/to/submodule, you should invoke the following:  
```
[submodule "argumentParser"]
	path = argumentParser
	url = git@github.com:danillucky1234/argumentParser.git
```
2. Next step is staging the changes via:  
`git add .gitmodules`  

3. Deleting from `.git/config` file  
In the framework of the next step, you should delete the relevant section from: `.git/config` file.  

4. Unstaging and removing file only from the index
Now you need to delete the appropriate section from:  
`git rm --cached argumentParser/`  

5. Deleting untracked files  
Invoke the following to delete the untracked files:  
`rm -rf .git/modules/argumentParser/`  

6. Commit changes  
Go on with commiting your changes usign git commit:  
`git commit -S -m "Removed submodule argumentParser"`

7. Cleaning submodule in local cloned copy  
This step should be run to clean the submodule completely in local cloned copy:  
`rm -rf argumentParser/`
