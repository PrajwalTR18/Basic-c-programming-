```c name=calculator.c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int choice;
    double a, b, result;

    while (1) {
        printf("\nSimple Calculator\n");
        printf("1) Add (+)\n");
        printf("2) Subtract (-)\n");
        printf("3) Multiply (*)\n");
        printf("4) Divide (/)\n");
        printf("5) Exit\n");
        printf("Choose an option (1-5): ");
        if (scanf("%d", &choice) != 1) {
            /* clear invalid input */
            int c;
            while ((c = getchar()) != '\n' && c != EOF) {}
            printf("Invalid input. Please enter a number between 1 and 5.\n");
            continue;
        }

        if (choice == 5) {
            printf("Goodbye!\n");
            break;
        }

        if (choice < 1 || choice > 5) {
            printf("Please choose a valid option (1-5).\n");
            continue;
        }

        printf("Enter first number: ");
        if (scanf("%lf", &a) != 1) { printf("Invalid number.\n"); break; }
        printf("Enter second number: ");
        if (scanf("%lf", &b) != 1) { printf("Invalid number.\n"); break; }

        switch (choice) {
            case 1:
                result = a + b;
                printf("Result: %.10g\n", result);
                break;
            case 2:
                result = a - b;
                printf("Result: %.10g\n", result);
                break;
            case 3:
                result = a * b;
                printf("Result: %.10g\n", result);
                break;
            case 4:
                if (b == 0.0) {
                    printf("Error: Division by zero is undefined.\n");
                } else {
                    result = a / b;
                    printf("Result: %.10g\n", result);
                }
                break;
            default:
                printf("Unknown option.\n");
        }
    }

    return EXIT_SUCCESS;
}
```
