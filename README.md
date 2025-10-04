# Basic C Programs

A collection of simple C programs for learning and reference.

## Programs Included:
1. **hello.c** - Interactive hello world program
2. **calculator.c** - Basic arithmetic calculator
3. **temperature.c** - Celsius/Fahrenheit converter
4. **factorial.c** - Recursive factorial calculator
5. **todo.c** - Simple command-line to-do list

## How to Compile and Run:
```bash
gcc -o program_name program_name.c
./program_name

// hello.c
#include <stdio.h>

int main() {
    char name[50];
    printf("Enter your name: ");
    scanf("%s", name);
    printf("Hello, %s! Welcome to C programming!\n", name);
    return 0;
}









