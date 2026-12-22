# EX-04-Using Conditional Statements

## AIM:

Write a C program to check whether the input value is equal to 1 using simple if statement.

## ALGORITHM:

1. Declare a variable to store the input value.
2. Use the scanf function to read the input value from the user.
3. Use an if statement to check if the input value is equal to 1.
4. If the condition in the if statement is true, print a message indicating that the input value is equal to 1.
5. Otherwise, print a message indicating that it's not equal to 1.
6. End the program.

## PROGRAM:

```c
#include <stdio.h>

int main()
{
    int n;

    printf("Enter a value: ");
    scanf("%d", &n);

    if (n == 1)
    {
        printf("The input value is equal to 1\n");
    }

    if (n != 1)
    {
        printf("The input value is not equal to 1\n");
    }

    return 0;
}
```

## OUTPUT:

```
Enter a value: 1
The input value is equal to 1
```

## RESULT:

Thus the program to check whether the input value is equal to 1 using simple if statement has been executed successfully.
