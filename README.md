# 16
```c 
#include <stdio.h>

#define MAX_N 10

/* Прототипы функций */
void read_matrix(float a[][MAX_N], int n);
void print_matrix(float a[][MAX_N], int n);

int main(void)
{
    float a[MAX_N][MAX_N];
    float diag[MAX_N];
    float trace = 0.0f;
    int n, i, j;

    printf("Введите размер матрицы n (1..%d): ", MAX_N);
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX_N) {
        printf("Ошибка: некорректный размер\n");
        return 1;
    }

    printf("Введите элементы матрицы %dx%d:\n", n, n);
    read_matrix(a, n);

    /* 1. Одномерный массив из диагональных элементов */
    for (i = 0; i < n; i++)
        diag[i] = a[i][i];

    /* 2. След матрицы — сумма элементов массива */
    for (i = 0; i < n; i++)
        trace += diag[i];

    printf("\nДиагональные элементы: ");
    for (i = 0; i < n; i++)
        printf("%.4g ", diag[i]);
    printf("\nСлед матрицы = %.4g\n", trace);

    if (trace == 0.0f) {
        printf("След равен нулю — деление на ноль, "
               "матрица оставлена без изменений\n");
        return 0;
    }

    /* 3. Преобразование: чётные строки (2-я, 4-я, ...) делим на след */
    for (i = 1; i < n; i += 2)      /* индексы 1, 3, 5... — чётные строки */
        for (j = 0; j < n; j++)
            a[i][j] /= trace;

    printf("\nМатрица после преобразования:\n");
    print_matrix(a, n);

    return 0;
}

/* Чтение квадратной матрицы с клавиатуры */
void read_matrix(float a[][MAX_N], int n)
{
    int i, j;
    for (i = 0; i < n; i++)
        for (j = 0; j < n; j++) {
            printf("A[%d][%d] = ", i + 1, j + 1);
            while (scanf("%f", &a[i][j]) != 1) {
                printf("Ошибка ввода, повторите: ");
                while (getchar() != '\n'); /* очистить буфер */
            }
        }
}

/* Печать матрицы */
void print_matrix(float a[][MAX_N], int n)
{
    int i, j;
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++)
            printf("%10.4f", a[i][j]);
        printf("\n");
    }
}
```
