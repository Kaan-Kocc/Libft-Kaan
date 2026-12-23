*This project has been created as part of the 42 curriculum by kkoc*

<div align="center">

<img src="assets/logo.png" alt="libft logo" width="320">

# Libft

**My own C library, rebuilt from scratch at 42 İstanbul.**

![Language](https://img.shields.io/badge/language-C-00599C?style=flat-square)
![School](https://img.shields.io/badge/school-42%20Istanbul-000000?style=flat-square)
![Norminette](https://img.shields.io/badge/norminette-passing-success?style=flat-square)
![Functions](https://img.shields.io/badge/functions-43-informational?style=flat-square)

[Description](#description) •
[Functions](#functions) •
[Instructions](#instructions) •
[Testing](#testing) •
[Resources](#resources)

</div>

---

## Description

Libft is a C library that I created as part of the 42 curriculum. The main goal of
the project is to recreate some standard C library functions and create additional
functions that can be useful in future projects.

The project helped me practice **pointers**, **strings**, **memory allocation**,
**file descriptors** and **linked lists**.

| | |
|---|---|
| **Output** | `libft.a` (static library built with `ar`) |
| **Functions** | 43: 23 from libc, 11 additional, 9 for linked lists |
| **Flags** | `-Wall -Wextra -Werror` |
| **Allowed external functions** | `malloc`, `free`, `write` |

---

## Functions

### Part 1: Libc functions

<table>
<tr><th>Characters</th><th>Memory</th><th>Strings</th><th>Conversion and allocation</th></tr>
<tr valign="top">
<td>

`ft_isalpha`<br>
`ft_isdigit`<br>
`ft_isalnum`<br>
`ft_isascii`<br>
`ft_isprint`<br>
`ft_toupper`<br>
`ft_tolower`

</td>
<td>

`ft_memset`<br>
`ft_bzero`<br>
`ft_memcpy`<br>
`ft_memmove`<br>
`ft_memchr`<br>
`ft_memcmp`

</td>
<td>

`ft_strlen`<br>
`ft_strlcpy`<br>
`ft_strlcat`<br>
`ft_strchr`<br>
`ft_strrchr`<br>
`ft_strncmp`<br>
`ft_strnstr`

</td>
<td>

`ft_atoi`<br>
`ft_calloc`<br>
`ft_strdup`

</td>
</tr>
</table>

<details>
<summary><b>What each Part 1 function does</b></summary>

| Function | Description |
|---|---|
| `ft_isalpha` | Checks if a character is an alphabetic character. |
| `ft_isdigit` | Checks if a character is a digit from `0` to `9`. |
| `ft_isalnum` | Checks if a character is either alphabetic or numeric. |
| `ft_isascii` | Checks if a character belongs to the ASCII character set. |
| `ft_isprint` | Checks if a character is printable. |
| `ft_toupper` | Converts a lowercase letter to uppercase. |
| `ft_tolower` | Converts an uppercase letter to lowercase. |
| `ft_memset` | Fills a memory area with a specific byte value. |
| `ft_bzero` | Sets a given number of bytes in memory to zero. |
| `ft_memcpy` | Copies a number of bytes from one memory area to another. |
| `ft_memmove` | Copies memory while handling overlapping memory areas safely. |
| `ft_memchr` | Searches for a byte in a memory area. |
| `ft_memcmp` | Compares two memory areas byte by byte. |
| `ft_strlen` | Returns the length of a string. |
| `ft_strlcpy` | Copies a string into a destination buffer with a size limit. |
| `ft_strlcat` | Appends a string to another string with a size limit. |
| `ft_strchr` | Finds the first occurrence of a character in a string. |
| `ft_strrchr` | Finds the last occurrence of a character in a string. |
| `ft_strncmp` | Compares two strings up to a specified number of characters. |
| `ft_strnstr` | Searches for a string inside another string up to a specified length. |
| `ft_atoi` | Converts a string representing an integer into an `int`. |
| `ft_calloc` | Allocates memory and initializes all bytes to zero. |
| `ft_strdup` | Creates a newly allocated copy of a string. |

</details>

### Part 2: Additional functions

These functions are not direct copies of the standard functions. They are additional
tools for working with strings and output.

| Function | Description |
|---|---|
| `ft_substr` | Creates a new string from a part of another string, starting at a given index. |
| `ft_strjoin` | Creates a new string by joining two strings together. |
| `ft_strtrim` | Removes the characters of a given set from the beginning and end of a string. |
| `ft_split` | Splits a string into an array of strings using a delimiter character. |
| `ft_itoa` | Converts an integer into a string. |
| `ft_strmapi` | Applies a function to every character and returns a new string with the results. |
| `ft_striteri` | Applies a function to every character, modifying the original string. |
| `ft_putchar_fd` | Writes a single character to a given file descriptor. |
| `ft_putstr_fd` | Writes a string to a given file descriptor. |
| `ft_putendl_fd` | Writes a string followed by a newline to a given file descriptor. |
| `ft_putnbr_fd` | Writes an integer to a given file descriptor. |

### Part 3: Linked lists

The list functions use the `t_list` structure:

```c
typedef struct s_list
{
    void            *content;
    struct s_list   *next;
}   t_list;
```

`content` is a `void *`, so a list can store any type of data. `next` points to the
next node, and the last node points to `NULL`.

| Function | Description |
|---|---|
| `ft_lstnew` | Allocates and creates a new node with the given content. |
| `ft_lstadd_front` | Adds a node to the beginning of a list. |
| `ft_lstadd_back` | Adds a node to the end of a list. |
| `ft_lstsize` | Counts the number of nodes in a list. |
| `ft_lstlast` | Returns the last node of a list. |
| `ft_lstdelone` | Frees one node and its content using a given delete function. |
| `ft_lstclear` | Frees a node and every node after it. |
| `ft_lstiter` | Applies a function to the content of every node. |
| `ft_lstmap` | Creates a new list by applying a function to every node's content. |

---

## Instructions

### Build

```bash
git clone https://github.com/Kaan-Kocc/Libft-Kaan.git
cd Libft-Kaan
make
```

| Command | What it does |
|---|---|
| `make` | Compiles every function, including the linked list ones, into `libft.a` |
| `make clean` | Removes the object files |
| `make fclean` | Removes the object files and `libft.a` |
| `make re` | Removes everything and builds the library again |

### Use it in your project

Include the header and link the library:

```c
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include "libft.h"

int	main(void)
{
	char	**words;
	char	*number;
	int		i;

	words = ft_split("  hello   42   istanbul  ", ' ');
	i = 0;
	while (words[i])
	{
		printf("word %d: %s\n", i, words[i]);
		free(words[i]);
		i++;
	}
	free(words);
	number = ft_itoa(INT_MIN);
	printf("itoa: %s\n", number);
	free(number);
	return (0);
}
```

```bash
cc main.c -L. -lft -o example
./example
```

```text
word 0: hello
word 1: 42
word 2: istanbul
itoa: -2147483648
```

---

## Testing

I test this library with my own tester,
[42 Common Core Project Tester](https://github.com/Kaan-Kocc/42-Common-Core-Project-Tester).
It checks the Makefile, norminette and every Part 1 and Part 2 function, and it can
find memory errors and leaks with AddressSanitizer:

```bash
git clone https://github.com/Kaan-Kocc/42-Common-Core-Project-Tester.git
./42-Common-Core-Project-Tester/libft/run.sh -a /path/to/Libft-Kaan
```

---

## Resources

- The 42 Libft subject
- `man` pages, for example `man strlen`, `man memcpy`, `man memset`, `man malloc`, `man free`
- C documentation

I used AI tools as an additional resource during development, mainly to understand
certain concepts, identify and correct mistakes in my code, and improve my
understanding of C and Libft functions. The code was reviewed and tested by me to make
sure I understood how it worked and that it followed the requirements of the Libft
project.
