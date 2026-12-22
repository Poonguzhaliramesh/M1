# EX-02-Conditional-Statements

## AIM:

Write a C program to read A values and check whether A is positive number or not.

## ALGORITHM:

1. Declare a variable to store the input value A.
2. Use the scanf function to read the value of A from the user.
3. Check if the value of A is greater than zero.
4. If A is greater than zero, print a message indicating that it's a positive number.
5. Otherwise, print a message indicating that it's not a positive number.
6. End the program.

## PROGRAM:

```c
#include <stdio.h>

int main()
{
    int A;

    printf("Enter the value of A: ");
    scanf("%d", &A);

    if (A > 0)
    {
        printf("%d is a positive number\n", A);
    }
    else
    {
        printf("%d is not a positive number\n", A);
    }

    return 0;
}
```

## OUTPUT:

```
Enter the value of A: 5
5 is a positive number
```

## RESULT:

Thus the program to read A values and check whether A is positive number or not has been executed successfully.
