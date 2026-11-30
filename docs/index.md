<div class="title-row" markdown>

![ACM BPDC Chapter](images/acm-logo.png){ .title-logo }

# C Programming - ACM Learn

</div>

## 1. Basic C program, input, output, and debugging

### Demonstration

```c
#include <stdio.h>
int main(void)
{
    int first, second, sum;

    printf("Enter two integers: ");
    scanf("%d %d", &first, &second);

    sum = first + second;

    printf("Sum = %d\n", sum);
    return 0;
}
```

### Explanation

- `#include <stdio.h>` provides standard input/output functions.
- `main()` is where program execution begins.
- Declare variables using suitable data types.
- `scanf()` reads input. For ordinary variables such as `int`, pass the variable's address using `&`.
- `printf()` displays output. The format specifier must match the value being printed.
- `return 0;` ends the program successfully by convention.

### Quick format-specifier reminder

|    Data    | Declaration | `scanf` | `printf` |               Used for                   |
|------------|-------------|---------|----------|------------------------------------------|
|   Integer  |  `int n;`   |   `%d`  |   `%d`   |        Whole numbers                     |
|  Character |  `char ch;` |   `%c`  |   `%c`   |          A character                     |
|    Float   |  `float x;` |   `%f`  |   `%f`   |      Floating-point values               |
|   Double   | `double x;` |   `%lf` |   `%f`   | More precision for floating-point values |

Another data type:

- `void` - No value / no return value
    - `void display(void)`
    - Not a variable type you can use

### QUESTION: Find the error

```c
int age;
scanf("%d", age);
```

**ANSWER:** `scanf("%d", &age);`

**EXPLANATION:** `scanf()` needs the address of the variable so that it knows where to store the input.

## 2. Selection statements 

### if/else if/else condition

An `if` runs its block only when its condition is true. An `if...else` chooses between two paths. An `else if` ladder checks conditions in order and executes the first matching branch.

```c
int mark = 82;

if (mark >= 90) {
    printf("S Grade\n");
} else if (mark >= 75) {
    printf("A Grade\n");
} else if (mark >= 60) {
    printf("B Grade\n");
} else {
    printf("Grade is low\n");
}
```

### switch statement

`switch` is useful when one expression is compared against several constant case values.

```c
int choice = 2;
switch (choice) {
    case 1:
        printf("Add\n");
        break;
    case 2:
        printf("Subtract\n");
        break;
    default:
        printf("Invalid choice\n");
}
```

**Special keywords**

- `break`: terminates the loop (all statements remaining in the loop are not executed. Control shifts to the statement immediately after the looping statement block).
    - Used in `for`, `while`, `do-while` and `switch` statements.
- `continue`: skips over the rest of the statements and continues with the next loop condition.
    - Used in `for`, `while` and `do-while` loops only.

## 3. Iteration Statements

### for and while loop

```c
int i = 1;
int sum = 0;
while (i <= 5) {
    sum = sum + i;
    i++;
}
printf("%d\n", sum);  // 15
```
This program can be written similarly in `for` loop

```c
for (int i = 1; i <= 5; i++) {
    printf("%d ", i);
}
```
Both loops are similar, `for` loop is essentially a shorter way of writing a `while` loop in C.
In both loops condition is checked before execution (Loops are executed at a minimum of zero times).

### do-while loop

Different from while loop(and for loop) since the body is executed before condition check (Loop is executed at a minimum of 1 time).

```c
int n;
do {
    printf("Enter a number (0 to stop): ");
    scanf("%d", &n);
} while (n != 0);
```
Same program in while loop

```c
int number;

printf("Enter a number (0 to stop): ");
scanf("%d", &number);

while (number != 0) {
    printf("You entered %d\n", number);

    printf("Enter a number (0 to stop): ");
    scanf("%d", &number);
}
```

### Which loop should they choose?

All loops are fundamentally the same and can be converted into one another. A little trick to choose:

- `for`: useful when the number of repetitions or loop range is known.
- `while`: useful when repetition depends on a condition and the number of iterations is not known in advance.
- `do...while`: useful when the body must run at least once, such as a menu prompt.

|     Loop     |                       When is condition checked?                  | Minimum executions |
|--------------|-------------------------------------------------------------------|--------------------|
|    `while`   |                       Before the body                             |          0         |
| `do...while` |                       After the body                              |          1         |
|     `for`    | Before each iteration, after initialisation/update as appropriate |          0         |

### Nested loops

Use nested loops when a task involves rows and columns, a matrix, or a repeated pattern.

```c
for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 4; col++) {
        printf("* ");
    }
    printf("\n");
}
```

The inner loop completes all four iterations for every outer-loop iteration.

## 4. Operators

Operators tell C what to do.

### Arithmetic operators and integer division

| Operator |    Meaning     | Example |
|----------|----------------|---------|
|    `+`   |    Addition    | `a + b` |
|    `-`   |   Subtraction  | `a - b` |
|    `*`   | Multiplication | `a * b` |
|    `/`   |    Division    | `a / b` |
|    `%`   |   Remainder    | `a % b` |

### Relational operators

Relational operators compare values and produce a truth result: true is represented as `1`, false as `0`.

- `<`, `<=`, `>`, `>=`
- `==` means "is equal to"; `!=` means "is not equal to".
- `=` assigns a value. Do not confuse `=` with `==`.

### Assignment operators

Assignment operators are used to assign values to variables.

Examples: `=`, `+=`, `-=`, `*=`, `/=`, `%=`

### Logical operators

Logical operators combine or reverse conditions:

| Operator | Meaning |                  True when                |
|----------|---------|-------------------------------------------|
|   `&&`   |   AND   |    Both conditions are non-zero / true    |
|   `||`   |   OR    | At least one condition is non-zero / true |
|   `!`    |   NOT   |         The condition is false            |

### Increment/Decrement

- `++` : increases value by 1
- `--` : decreases value by 1

Two types:

- Prefix (`++m` / `--m`)
- Postfix (`m++` / `m--`)

Prefix and postfix both change the variable by one. The difference matters when the increment/decrement expression is part of a larger expression: prefix changes first and then produces the new value; postfix produces the old value and then changes the variable.

### Common lab mistakes

- Using `=` instead of `==` in a comparison.
- Forgetting to update the loop variable in a `while` loop.
- Using `i <= size` when valid indices or loop values stop at `size - 1`.
- Accidentally putting a semicolon immediately after `if`, `while`, or `for`.
- Forgetting that `do...while` ends with a semicolon.

## 5. Arrays

An array stores multiple values of the same data type under one name. Instead of declaring many separate integer variables, we can declare one array and access each element using an index.
```c
int marks[5] = {70, 82, 65, 91, 78};
```

The valid indices are `0` to `4`. The size is five elements; `marks[5]` is outside the array.

### Initiallizing an Array

```c
#include <stdio.h>
void main(){
    int i, arr[10];
    for (i=0; i <10; i++){
        printf("Enter element");
        scanf("%d", &arr[i]);
    }
}
```

### Traversing an Array

```c
#include <stdio.h>
int marks[5] = {70, 82, 65, 91, 78};
int sum = 0;

for (int i = 0; i < 5; i++) {
    sum += marks[i];
}
printf("Sum = %d\n", sum);
```
`i` takes the values `0, 1, 2, 3, 4`. The condition is `i < 5`, not `i <= 5`.

### Two-dimensional Array

A two-dimensional array is useful for table-like data, such as a matrix. It has a row index and a column index.”

```c
#include <stdio.h>
int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
for (int r = 0; r < 2; r++) {
    for (int c = 0; c < 3; c++) {
        printf("%d ", matrix[r][c]);
    }
    printf("\n");
}
```
The outer loop selects a row; the inner loop visits the columns in that row.

### Some examples

**Average**

```c
#include <stdio.h>
int main(void)
{
    int marks[5];
    int sum = 0;
    float average;
    for (int i = 0; i < 5; i++) {
        printf("Enter mark %d: ", i + 1);
        scanf("%d", &marks[i]);
        sum += marks[i];
    }
    average = sum / 5.0f;
    printf("Average = %.2f\n", average);
    return 0;
}
```
**Largest number**

```c
#include <stdio.h>
int numbers[5] = {12, 4, 27, 9, 18};
int largest = numbers[0];
for (int i = 1; i < 5; i++) {
    if (numbers[i] > largest) {
        largest = numbers[i];
    }
}
printf("Largest = %d\n", largest);
```
**Check for the target element**

```c
#include <stdio.h>
int numbers[5] = {12, 4, 27, 9, 18};
int target = 9;
int found = 0;
for (int i = 0; i < 5; i++) {
    if (numbers[i] == target) {
        found = 1;
        break;
    }
}
if (found)
    printf("Found\n");
else
    printf("Not found\n");
```

**Selection Sort**

```c
#include <stdio.h>
#include <math.h>
int main(){
    int a[8]={5,9,1,7,8,-2,24,2}, i, j, imin, len=8, temp;
    for (i=0; i<len; i++){
        imin = i;
        for (j = (i+1); j<len; j++){
            if (a[imin] > a[j]){
                imin = j;}
        }
        temp = a[i];
        a[i] = a[imin];
        a[imin] = temp;
        }
        for(i=0; i<len; i++){
            printf("%d", a[i]);}
}
```

In an array, the `sizeof` operator gives the total size of the array in bytes. To find the number of elements, divide by the size of one element.

```c
int arr[10] = {1,2,3,4,5,6,7,8,9,10};
int size = sizeof(arr);
printf("%d", size);
```
Output: 40  //each element- 4 bytes, 10 elements = 40 bytes.

## 6. Strings

In C, a string is not a separate built-in data type. It is stored as an array of characters, and the null character `\0` marks where the string ends.

```c
char word[] = "Hello";
```

Conceptually, the array contains:

![Array of characters: index 0-5 holds H, e, l, l, o, \0](images/char-array-table.png){ .array-figure }

There are five visible characters, but six array positions including the terminator.
(character - 'a', string - "a")

### Reading Strings

```c
char name[20];
scanf("%19s", name);
```

`%s` stops at whitespace, so input `New York` reads only `New`. The width limit helps avoid writing beyond the array.

To read a line including spaces:

```c
char line[100];
fgets(line, sizeof(line), stdin);
```

If `fgets()` follows a `scanf()` call, the newline left in the input buffer may be read immediately. You may need to consume the pending newline before reading the line.

### String functions

Common string functions from `<string.h>`:

- `strlen(s)` - number of characters before `'\0'`.
- `strcpy(dest, src)` - copies a string; destination must have enough space.
- `strcat(dest, src)` - appends a string; destination must have enough space.
- `strcmp(a, b)` - returns `0` when the strings are equal, +ive when a > b, -ive when a < b
### Character functions

Common string functions from `ctype.h`:

- `islower(c)` - checks if lowercase letter
- `isupper(c)` - checks if uppercase letter
- `isdigit(c)` - checks if decimal digit
- `isspace(c)` - checks if space
- `isalpha(c)` - checks if alphabetic
- `toupper(c)` - converts to uppercase
- `tolower(c)` - converts to lowercase
## 7. User defined Functions

A function is a named block of code designed to perform a task. Functions make programs easier to organise, reuse, read, test, and debug. `main()` is also a function.
A function has three important parts:

1. **Declaration / prototype:** tells the compiler the function's name, return type, and parameters.
2. **Definition:** contains the actual function body.
3. **Call:** transfers control to the function to perform its task.

### Functions: turn a repeated task into a function

```c
#include <stdio.h>

int square(int number);  // prototype
int main(void)
{
    int value;

    printf("Enter a number: ");
    scanf("%d", &value);

    printf("Square = %d\n", square(value));
    return 0;
}

int square(int number)   // definition
{
    return number * number;
}
```

- **Prototype:** tells the compiler the function name, return type, and parameters.
- **Definition:** contains the function's code.
- **Call:** executes the function.

### Parameters and return values

The values supplied in the function call are actual arguments. The parameters in the function definition receive those values. A non-void function returns a value using `return`. A `void` function does not return a value.

```c
void greet(void)
{
    printf("Hello\n");
}
```

### Call-by-value

In ordinary call-by-value, the function receives a copy of the argument. Changing the parameter does not change the caller's original variable.

```c
void change(int x)
{
    x = 100;
}

int main(void)
{
    int n = 5;
    change(n);
    printf("%d\n", n);  // 5
}
```

When an array is passed to a function, the function can modify the original array elements.

### Scope

- A local variable is declared inside a function or block and is usable within that scope.
- A global variable is declared outside functions and can be accessed by functions after its declaration, subject to scope rules.
- If a local variable and a global variable have the same name, the nearer local declaration hides the global one within that scope.

## 8. Structures

An array groups multiple values of the same type. But a student record needs different kinds of information together: a name, an ID, and a CGPA. A structure lets us define one record containing members of different types.

### Declaring Structures and Accessing Members

Create and initialise a structure variable:

```c
struct student {
    char name[20];
    int id;
    float cgpa;
};
```

```c
struct student s1 = {"Amina", 101, 8.7f};
```

Access members with the dot operator:
```c
printf("%s %d %.1f\n", s1.name, s1.id, s1.cgpa);
s1.cgpa = 9.0f;
```

### Structures: group related information

```c
struct Student {
    int id;
    char name[30];
    float mark;
};

int main(void)
{
    struct Student s1 = {101, "Amina", 86.5f};

    printf("%d %s %.1f\n", s1.id, s1.name, s1.mark);
    return 0;
}
```

```c
struct Student {
    int id;
    char name[30];
    float mark;
}s1,s2;
```

### Array of  structures and Pointer access

- A structure groups related members, which may have different data types.
- Use `.` to access a member through a structure variable: `s1.id`.
- Use `->` to access a member through a pointer to a structure: `ptr->id`.

```c
struct student classList[2] = {
    {"Amina", 101, 8.7f},
    {"Omar", 102, 8.2f}
};

printf("%s\n", classList[1].name);

struct student *p = &classList[0];
printf("%s\n", p->name);
```

**Practical cue:** If a question asks you to store several records, think about an array of structures. If it asks you to repeat a calculation or task, think about a function.

## 9. Pointers 

A normal variable stores a value. Every variable also occupies memory, and that memory has an address. A pointer is a variable whose value is an address.

### Start with the three operations

```c
int x = 10;
int *p = &x;
```

- `x` : the value stored in `x`.
- `&x` : the address of `x`.
- `p` : the address stored in the pointer.
- `*p` : the value at the address stored in `p`.

### Demonstrate modifying a variable through a pointer

```c
#include <stdio.h>

int main(void)
{
    int x = 10;
    int *p = &x;

    printf("x = %d\n", x);
    printf("*p = %d\n", *p);

    *p = 50;

    printf("x after update = %d\n", x);
    return 0;
}
```
`p` stores the address of `x`. `*p = 50` follows that address and changes the value stored in `x`. Therefore, printing `x` after the assignment gives `50`.

A simple memory diagram:

```text
x: [10]  <--- p stores the address of x
    p
```

After `*p = 50`:

```text
x: [50]  <--- p still stores the address of x
    p
```

### `&` versus `*`

| Expression |                 Meaning                |
|------------|----------------------------------------|
|    `x`     |              Value of `x`              |
|    `&x`    |             Address of `x`             |
|    `p`     |      Address stored in pointer `p`     |
|    `*p`    |   Value at the address stored in `p`   |
|    `&p`    | Address of the pointer variable itself |

The `*` symbol has two related uses: in a declaration, it says the variable is a pointer; in an expression, it dereferences a pointer. Use the context to understand which meaning applies.

### Redirect a pointer

```c
int a = 10;
int b = 20;
int *p = &a;
*p = 15;   // changes a

p = &b;    // p now points to b
*p = 25;   // changes b
```

At the end, `a` is `15` and `b` is `25`.

### Swap two values

```c
#include <stdio.h>

void swap(int *a, int *b)
{
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(void)
{
    int x = 10;
    int y = 20;

    swap(&x, &y);

    printf("%d %d\n", x, y);
    return 0;
}
```

**Walk through the call:**

1. `swap(&x, &y)` passes the addresses of the original variables.
2. The pointer parameters receive those addresses.
3. Dereferencing the pointers accesses the original values.
4. The assignments exchange the values in the caller's variables.

### Pointers and arrays

```c
int values[4] = {10, 20, 30, 40};
int *p = values;

printf("%d\n", *p);       // 10
printf("%d\n", *(p + 1)); // 20
printf("%d\n", p[2]);     // 30
```

For an array, `values[i]` and `*(values + i)` access the same element.

### Examples

```c
int x = 7;
int *p = &x;
*p = *p + 5;
printf("%d\n", x);
```
**Answer:** `12`.

```c
int x = 5;
int *p;
p = &x;
*p = *p + 3;
printf("%d %d\n", x, *p);
```
**Answer:** 8 8

What is wrong here?
```c
int *p;
*p = 50;
```

**Answer:** `p` has not been initialised to point to valid memory. Dereferencing it is invalid. A pointer must be assigned a valid target address before use.

## 10. Dynamic memory allocation 

### When is dynamic allocation useful?

A normal array has a size that is fixed when it is declared. But sometimes we only know how many elements we need while the program is running. Dynamic memory allocation lets the program request memory at runtime.

Include `<stdlib.h>`.

|   Function  |                                 Purpose                                        |
|-------------|--------------------------------------------------------------------------------|
|  `malloc()` |              Allocates a block of bytes; contents are uninitialised            |
|  `calloc()` | Allocates space for multiple elements and zero-initialises the allocated bytes |
| `realloc()` |                 Attempts to resize an allocated block; it may move             |
|   `free()`  |                        Releases dynamically allocated memory                   |

### Broad Memory picture

There are two sections of your computer's RAM that your program uses to store data

**Stack:** A common area for function calls and local variables. Storage is managed automatically, and local variables generally stop being valid when their function or block ends.

**Heap:** A common area used for dynamic memory allocation. The program requests memory using functions such as `malloc()` and releases it using `free()`. The allocated memory does not automatically get freed just because the function that requested it ends.

### Demonstrate a dynamic array

For `malloc()`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int n, *numbers;

    printf("How many numbers? ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Invalid size\n");
        return 1;
    }

    numbers = (int*) malloc(n * sizeof(int));

    if (numbers == NULL) {
        printf("Allocation failed\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        scanf("%d", &numbers[i]);
    }

    for (int i = 0; i < n; i++) {
        printf("%d ", numbers[i]);
    }

    free(numbers);
    numbers = NULL;
    return 0;
}
```

```c
cptr =(char*) malloc(20);
sptr = (struct stud*) malloc (10 * sizeof(struct stud));
```

For `calloc()`:
```c
numbers = (int*) calloc(n, sizeof(int));
```
```c
cptr =(char*) calloc(20, sizeof(char));
sptr = (struct stud*) calloc (10, sizeof(struct stud));
```

For `realloc()`:

```c
int *temp = realloc(ptr, new_n * sizeof(int));
if (temp != NULL) {
    ptr = temp;
}

char *ctemp = realloc(cptr, new_char * sizeof(char));
if (ctemp != NULL) {
    cptr = ctemp;
}

struct stud *stemp = realloc(sptr, new_stud * sizeof(struct stud));
if (stemp != NULL) {
    sptr = stemp;
}
```

### Two errors to distinguish

- **Memory leak:** allocated memory is not released when it is no longer needed.
- **Dangling pointer:** a pointer is used after the memory it refers to has been freed or is no longer valid.

## 11. File management 

### File modes students should recognise

|  Mode  |                         Purpose                   |
|--------|---------------------------------------------------|
|  `"r"` |                Read an existing file              |
|  `"w"` | Write; creates a file or erases existing contents |
|  `"a"` |   Append at the end; preserves existing contents  |
| `"r+"` |         Read and write an existing file           |
| `"w+"` |     Read and write; truncates existing contents   |
| `"a+"` |                   Read and append                 |

For binary files, modes include `b`, such as `"rb"` and `"wb"`.
`"w"` can erase existing file contents. Use `"a"` when the task is to add new content at the end.

### The file-handling sequence

**Declare → Open → Check → Read/Write → Close**

### Demonstrate writing to a text file

```c
#include <stdio.h>

int main(void)
{
    FILE *fp;                         // 1. declare
    fp = fopen("data.txt", "w");     // 2. open

    if (fp == NULL) {                 // 3. check
        printf("Could not open file\n");
        return 1;
    }

    fprintf(fp, "Hello file!\n");    // 4. write
    fclose(fp);                       // 5. close
    return 0;
}
```

Explain:

- `FILE *fp` declares a file pointer.
- `fopen()` opens the file.
- `NULL` means the file could not be opened.
- `fprintf()` writes formatted data to the file.
- `fclose()` closes the file.

### Demonstrate reading a text file character by character

```c
#include <stdio.h>

int main(void)
{
    FILE *fp = fopen("data.txt", "r");

    if (fp == NULL) {
        printf("Could not open file\n");
        return 1;
    }

    int ch;

    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    fclose(fp);
    return 0;
}
```

Other functions to recognise:

- `fputc()` : write one character.
- `fputs()` : write a string.
- `fprintf()` : write formatted data.
- `fgetc()` : read one character.
- `fgets()` : read a line or bounded sequence of characters.
- `fscanf()` : read formatted data.
- `fwrite()` and `fread()` : write and read blocks of binary data.

### Example 

Example:
```c
FILE *fp = fopen("message.txt", "w");
if (fp == NULL) {
    return 1;
}

fputc('A', fp);                       // one character
fputs("Hello World\n", fp);          // a string
fprintf(fp, "%d %s %.1f\n", 101, "Asha", 85.5); // formatted data

fclose(fp);
```

### Reading formatted records

If each record contains three fields - an integer, a name, and a floating-point mark - check that all three fields were read:

```c
int id;
char name[30];
float mark;

while (fscanf(fp, "%d %29s %f", &id, name, &mark) == 3) {
    printf("%d %s %.1f\n", id, name, mark);
}
```

### Binary file pattern

```c
struct Student {
    int id;
    char name[30];
    float marks;
};

struct Student s = {101, "Asha", 85.5f};
FILE *fp = fopen("student.dat", "wb");
if (fp == NULL) {
    return 1;
}
fwrite(&s, sizeof(struct Student), 1, fp);
fclose(fp);
```

To read it back:

```c
struct Student s;
FILE *fp = fopen("student.dat", "rb");
if (fp == NULL) {
    return 1;
}

if (fread(&s, sizeof(struct Student), 1, fp) == 1) {
    printf("%d %s %.1f\n", s.id, s.name, s.marks);
}
fclose(fp);
```

### File-handling practical checklist

- Did you declare `FILE *`?
- Did you use the correct file name and mode?
- Did you check `fp == NULL`?
- Did you use the correct read/write function?
- Did you check the return value when reading records?
- Did you close the file?

## 12. Recursion 

Recursion is when a function calls itself to solve a smaller version of the same problem.

### Factorial example

```c
#include <stdio.h>

int factorial(int n)
{
    if (n == 0) {
        return 1;                 // base case
    }

    return n * factorial(n - 1);  // recursive case
}

int main(void)
{
    printf("%d\n", factorial(4));
    return 0;
}
```

A recursive function needs:

1. A **base case** that stops further calls.
2. A **recursive case** that moves towards the base case.

Trace `factorial(4)`:

```text
factorial(4) = 4 * factorial(3)
             = 4 * 3 * factorial(2)
             = 4 * 3 * 2 * factorial(1)
             = 4 * 3 * 2 * 1 * factorial(0)
             = 4 * 3 * 2 * 1 * 1
             = 24
```

Each call waits for the next call to return. The calls are completed in reverse order (last in, first out).
If there is no base case, or the recursive call never gets closer to the base case, the calls keep piling up. This can cause a stack overflow.

### Common mistakes

- No base case.
- Recursive call does not move towards the base case.
- Incorrect return expression.
- Confusing the order of output before and after the recursive call.

### Example

```c
void Down(int n)
{
    if (n == 0) 
        return;

    printf("%d ", n);
    Down(n - 1);
}
```

**Answer:** 3 2 1

## 13. Quick lab Linux commands

- `mkdir <directory_name>` : Make a new directory
- `cd <directory_name>` : Change directory
- `nano <file_name>.c` : Make a new C file / edit an existing C file
    - To edit file: `Ctrl + O` : Edit file name and press `Y`
    - To save file: `Ctrl + O`, then `Enter`
    - To exit file editor: `Ctrl + X`
- `cc <file_name>.c` : To compile; by default, this creates an executable named `a.out`
- `./a.out` : To execute the compiled program
