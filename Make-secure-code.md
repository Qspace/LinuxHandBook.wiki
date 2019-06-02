# Avoid overflow buffer attack

In place of strcpy or strcat, use the corresponding strncpy or strncat functions that take the length of data to be copied.
char *strncpy(char *destination, const char *source, size_t n);

In place of gets() or using scanf to read in a string, use fgets()
https://www.cprogramming.com/tutorial/secure.html

