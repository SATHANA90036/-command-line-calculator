#include <stdio.h>

int main(void) {
    char op;
    double a, b;

    printf("Enter an expression (e.g., 12.5 * 4): ");
    if (scanf("%lf %c %lf", &a, &op, &b) != 3) {
        printf("Invalid input. Use format: number operator number\n");
        return 1;
    }

    switch (op) {
        case '+':
            printf("Result: %.2f\n", a + b);
            break;
        case '-':
            printf("Result: %.2f\n", a - b);
            break;
        case '*':
            printf("Result: %.2f\n", a * b);
            break;
        case '/':
            if (b == 0.0) {
                printf("Error: Division by zero.\n");
                return 1;
            }
            printf("Result: %.2f\n", a / b);
            break;
        default:
            printf("Unsupported operator '%c'. Use +, -, *, or /.\n", op);
            return 1;
    }

    return 0;
}
# -command-line-calculator
