Basic Usage :
```
classCreator [Project Name] [-miMCfA] ...
```
---
ClassCreator is a programm who need parameters to be used.
There is some options for,

Required :
```
As first argument you need to write your project name.
```

Program Architecture (for more information, go to complex Architecture) :
```
- 'A' : this option must be followed by a file .txt with the good file formating
- 'i' : for inheritance on your whole project 
- 'I' : as for inheritance this will add an Interface on your whole project
```

Compilation :
```
- 'M' : ClassCreator will create a Makefile ready to be used
- 'C' : ClassCreator will create a CMakeLists.txt ready to be used
```

Others :
```
- 'm' : for a main.cpp (main function)
```

**WARNINGS** :

ClassCreator will automatically create a folder for your project base.

Inside This folder ClassCreator will create 2 other folders, src/ and inc/ folders.

All files will have his own folder (except .hpp & Interface).

If your configuration can be build, ClassCreator will build your project.