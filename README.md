*This project has been created as part of the 42 curriculum by tny-onin.*

# DESCRIPTION
## Concept
The get_next_line project involves coding a function that returns a line read from a file descriptor (fd). Whether it's a local file, standard input, or even a network, the function must be able to read the content line by line efficiently.
## technical objective
- #### Static variables :
Control over data persistence between mulitpile function calls.
- #### Memory Management :
Rigorous dynamic allocation (malloc/free) to prevent memory leaks.
- #### Buffer Manipulation :
Reading in chunks of variable size defined by the BUFFER_SIZE macro.
- #### File descriptors :
In-depth understanding of the interaction between the software and the file system.
## Functionality
- Read an entire line with each call.
- Handle BUFFER_SIZE values from 1 to 1000000.
- Support reading multiple file descriptor in the same time. (BONUS)
- Guaranteed memory leak-free.
# INSTRUCTIONS
## Use
#### 1. Include the header in the code :
```c
#include "get_next_line.h"
```
```c
#include "get_next_line.h" //BONUS
```
#### 2. Compile with the desired buffer size :
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c

```
#### 3. Example
##### main.c
```c
#include "get_next_line.h"

int main(void)
{
    int fd = open("test.txt", O_RDONLY);
    char *line;
    
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    
    return (0);
}
```

##### texte
```txt
Cette line est la premiere.
La deuxieme ligne est ici.

on a sauter une ligne et celle ci est la derniere.
```
# RESOURCES
- [w3school static Keyword](https://www.w3schools.com/c/ref_keyword_static.php)
- [w3school Files](https://www.w3schools.com/c/c_files.php)
- AI was also usefull for the implementation for asking all features that we need.

# OTHERS
`stdlib.h` : a C langage library  grouping functions to manage mamory, number conversion, and controle processus.

`fcntl.h` : a library that manipulates the properties of open file descriptors (fd).

`unistd.h` : this library is the door of emtry for systms call.