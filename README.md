# Linux-IPC--Pipes
Linux-IPC-Pipes


# Ex03-Linux IPC - Pipes

# AIM:
To write a C program that illustrate communication between two process using unnamed and named pipes

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - pipe(), fifo()

### Step 3:

Testing the C Program for the desired output. 

# PROGRAM:

## C Program that illustrate communication between two process using unnamed pipes using Linux API system calls
```

#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/types.h>

int main()
{
    int fd[2];
    pid_t pid;
    char message[] = "Hello from Parent";
    char buffer[100];

    pipe(fd);
    pid = fork();

    if (pid > 0)
    {
        close(fd[0]);
        write(fd[1], message, strlen(message) + 1);
        close(fd[1]);
    }
    else
    {
        close(fd[1]);
        read(fd[0], buffer, sizeof(buffer));
        printf("Child received: %s\n", buffer);
        close(fd[0]);
    }

    return 0;
}

```




## OUTPUT
```
Child received: Hello from Parent
```

## C Program that illustrate communication between two process using named pipes using Linux API system calls

```

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <string.h>
#include <sys/wait.h>

#define FIFO_FILE "/tmp/my_fifo"

int main()
{
    int fd;
    pid_t pid;
    char message[] = "Hello through Named Pipe";
    char buffer[100];

    mkfifo(FIFO_FILE, 0666);

    pid = fork();

    if (pid > 0)
    {
        fd = open(FIFO_FILE, O_WRONLY);
        write(fd, message, strlen(message) + 1);
        close(fd);

        wait(NULL);
        unlink(FIFO_FILE);
    }
    else
    {
        fd = open(FIFO_FILE, O_RDONLY);
        read(fd, buffer, sizeof(buffer));
        printf("Child received: %s\n", buffer);
        close(fd);
    }

    return 0;
}

```



## OUTPUT
```
Child received: Hello from Parent
```

# RESULT:
The program is executed successfully.
