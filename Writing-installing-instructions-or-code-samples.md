When writing installing instructions, oftentimes there are pieces of code specific to each computer. We will follow the following convention:

* When including a user specific term use "<>", for example:
>To remove a file in the terminal, type
>```
>rm <path/myfile.ext>
>````

* When including optional parts of code, use "[]" and then specify what each option does. For example:
>To remove a non-empty folder, type
>```
>rm [-rf] <path/folder/>
>````
options: `r` removes the folder recursively, that is, the whole path. `f` forces the erasure, given that the folder is not empty.
