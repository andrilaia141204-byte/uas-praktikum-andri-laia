#include <stdio.h>

int main() {
    int data[15] = {45, 12, 78, 34, 89, 23, 67, 10, 56, 91, 5, 39, 72, 18, 60};
    int i, j, temp;

    printf("=== ARRAY SEBELUM DIURUTKAN ===\n");
    for (i = 0; i < 15; i++) {
        printf("%d ", data[i]);
    }
    printf("\n\n");

    printf("=== PROSES PENGURUTAN (BUBBLE SORT) ===\n");

    for (i = 0; i < 14; i++) {
        for (j = 0; j < 14 - i; j++) {
         if (data[j] > data[j + 1]) {

                temp = data[j];
                data[j] = data[j + 1];
                data[j + 1] = temp;

            printf("Tukar %d dan %d : ",
                       data[j], data[j + 1]);
             for (int k = 0; k < 15; k++) {
                    printf("%d ", data[k]);
                }
                printf("\n");
               }
             }
         }
     printf("\n=== HASIL AKHIR SETELAH DIURUTKAN ===\n");
    for (i = 0; i < 15; i++) {
        printf("%d ", data[i]);
    }

    printf("\n");

    return 0;
}
