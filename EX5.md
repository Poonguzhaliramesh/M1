# EX-05-Calculating Total, Percentage, And Division Using Conditional Statements

## AIM:

To write a C program that reads marks of three subjects, calculates the total and percentage, and then determines the division (First, Second, Pass, or Fail) based on the percentage and minimum marks criteria.

## ALGORITHM:

1. Start
2. Declare integer variables m1, m2, m3 for marks, and float variables tot, per.
3. Input the marks for three subjects.
4. Calculate total marks: tot = m1 + m2 + m3
5. Calculate percentage: per = tot / 3
6. Display total and percentage.
7. Check if all marks are greater than or equal to 40.
8. If yes:
   - If percentage >= 60: Print "Division = First"
   - Else if percentage >= 48: Print "Division = Second"
   - Else if percentage >= 36: Print "Division = Pass"
9. Else: Print "Division = Fail"
10. End

## PROGRAM:

```c
#include <stdio.h>

int main()
{
    int m1, m2, m3;
    float tot, per;

    printf("Enter marks of three subjects: ");
    scanf("%d %d %d", &m1, &m2, &m3);

    tot = m1 + m2 + m3;
    per = tot / 3;

    printf("Total = %.2f\n", tot);
    printf("Percentage = %.2f\n", per);

    if (m1 >= 40 && m2 >= 40 && m3 >= 40)
    {
        if (per >= 60)
        {
            printf("Division = First\n");
        }
        else if (per >= 48)
        {
            printf("Division = Second\n");
        }
        else if (per >= 36)
        {
            printf("Division = Pass\n");
        }
    }
    else
    {
        printf("Division = Fail\n");
    }

    return 0;
}
```

## OUTPUT:

```
Enter marks of three subjects: 70 65 60
Total = 195.00
Percentage = 65.00
Division = First
```

## RESULT:

The program successfully takes three subject marks, calculates the total and percentage, and correctly determines the division based on predefined grading logic.
