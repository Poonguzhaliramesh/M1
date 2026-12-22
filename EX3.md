# EX-03-Operators-Expressions

## AIM:

Write a program to find minimum between two fraction numbers using conditional operator or ternary operator.

## ALGORITHM:

1. Declare variables to store the two fraction numbers and the result.
2. Use the printf function to prompt the user to enter the first fraction number (numerator and denominator separately).
3. Use the scanf function to read the numerator and denominator of the first fraction.
4. Repeat steps 2 and 3 to get the second fraction from the user.
5. Calculate the decimal values of both fractions by dividing the numerators by the denominators.
6. Use the conditional (ternary) operator to compare the decimal values and store the minimum value in the result variable.
7. Print the minimum value.

## PROGRAM:

```c
#include <stdio.h>

int main()
{
    int n1, d1, n2, d2;
    float f1, f2, min;

    printf("Enter numerator and denominator of first fraction: ");
    scanf("%d %d", &n1, &d1);

    printf("Enter numerator and denominator of second fraction: ");
    scanf("%d %d", &n2, &d2);

    f1 = (float)n1 / d1;
    f2 = (float)n2 / d2;

    min = (f1 < f2) ? f1 : f2;

    printf("Minimum value is: %.2f\n", min);

    return 0;
}
```

## OUTPUT:

```
Enter numerator and denominator of first fraction: 3 4
Enter numerator and denominator of second fraction: 2 5
Minimum value is: 0.40
```

## RESULT:

Thus the program to find minimum between two fraction numbers using conditional operator or ternary operator has been executed successfully.
