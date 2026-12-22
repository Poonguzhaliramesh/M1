# EX-01-Datatypes-Operators

## AIM:

Write a C program to read 3 characters one by one and print the characters in a reverse order.

## ALGORITHM:

1. Declare three character variables to store the input characters.
2. Use the scanf function to read the characters one by one from the user.
3. Print the characters in reverse order using the printf function.
4. End the program.

## PROGRAM:

```c
#include <stdio.h>

int main()
{
    char a, b, c;

    printf("Enter first character: ");
    scanf(" %c", &a);

    printf("Enter second character: ");
    scanf(" %c", &b);

    printf("Enter third character: ");
    scanf(" %c", &c);

    printf("Characters in reverse order: %c %c %c\n", c, b, a);

    return 0;
}
```

## OUTPUT:

```
Enter first character: A
Enter second character: B
Enter third character: C
Characters in reverse order: C B A
```

## RESULT:

Thus the program to read 3 characters one by one and print the characters in a reverse order has been executed successfully.
