*This project has been created as part of the 42 curriculum by gfranca.*

# get_next_line

## Description

The goal of this project is to create a function called `get_next_line()` that reads and returns one line at a time from a file descriptor.

This function can be used to read files, standard input, or any valid file descriptor efficiently, while preserving the reading state between function calls through the use of static variables.

The project focuses on understanding file descriptors, memory management, static variables, and buffer-based reading in C.

---

## Instructions

### Compilation

Compile your files with:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c
```

### Usage

Include the header file in your program:

```c
#include "get_next_line.h"
```

Example:

```c
#include <fcntl.h>
#include <stdio.h>
#include "get_next_line.h"

int main(void)
{
	int		fd;
	char	*line;

	fd = open("file.txt", O_RDONLY);
	while ((line = get_next_line(fd)))
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

### Bonus

The bonus version supports:

* Reading from multiple file descriptors simultaneously.
* Using only one static variable.

Bonus files:

```text
get_next_line_bonus.c
get_next_line_bonus.h
get_next_line_utils_bonus.c
```

---

## Algorithm Explanation

The implementation follows these steps:

1. Read data from the file descriptor using a buffer of size `BUFFER_SIZE`.
2. Store the read content in a static variable so information is preserved between calls.
3. Continue reading until a newline character (`'\n'`) or the end of file is reached.
4. Extract the next complete line from the stored content.
5. Save any remaining characters for future calls.
6. Return the extracted line.
7. When no more data is available, free the allocated memory and return `NULL`.

### Why this algorithm?

This approach was chosen because:

* It minimizes the number of system calls to `read()`.
* It correctly handles files of any size.
* It preserves unread data between function calls.
* It satisfies the project requirement of returning exactly one line per call.
* It can be extended to support multiple file descriptors in the bonus part.

---

## Resources

### Documentation

* The Open Group — `read()` manual page
* Linux `man` pages (`man read`, `man open`, `man close`)
* 42 Subject PDF
* C Standard Library Documentation

### Tutorials and Articles

* Understanding File Descriptors in C
* Dynamic Memory Allocation (`malloc` and `free`)
* Static Variables in C
* String Manipulation in C

### AI Usage

AI tools were used exclusively as learning and documentation aids.

Tasks assisted by AI:

* Clarifying project requirements.
* Reviewing code structure and organization.
* Explaining concepts such as static variables, file descriptors, and memory management.
* Assisting in the writing of this README.

No code was copied directly without understanding, testing, and adapting it to the project requirements.

---

## Project Structure

```text
.
├── get_next_line.c
├── get_next_line.h
├── get_next_line_utils.c
├── get_next_line_bonus.c
├── get_next_line_bonus.h
├── get_next_line_utils_bonus.c
└── README.md
```

---

## Author

* gfranca
