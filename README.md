#include <stdio.h>
#define TAM 5

int main() {
    int codigos[TAM];
    float precios[TAM];
    int i;

    for (i = 0; i < TAM; i++) {
        do {
            printf("Ingrese el codigo de barras (1-999999999): ");
            scanf("%d", &codigos[i]);
            if (codigos[i] <= 0 || codigos[i] > 999999999) {
                printf("Error. El codigo de barras debe estar entre 1 y 999999999\n");
            }
        } while (codigos[i] <= 0 || codigos[i] > 999999999);

        do {
            printf("Ingrese el precio: ");
            scanf("%f", &precios[i]);
            if (precios[i] < 0) {
                printf("Error. El precio no puede ser negativo\n");
            }
        } while (precios[i] < 0);
    }

    printf("\nCodigo        Precio\n");
    for (i = 0; i < TAM; i++) {
        printf("%-12d %.2f\n", codigos[i], precios[i]);
    }

    float max = precios[0], min = precios[0];
    int codigoMax = codigos[0], codigoMin = codigos[0];

    for (i = 1; i < TAM; i++) {
        if (precios[i] > max) {
            max = precios[i];
            codigoMax = codigos[i];
        }
        if (precios[i] < min) {
            min = precios[i];
            codigoMin = codigos[i];
        }
    }

    printf("\nMas caro: [%d] %.2f\n", codigoMax, max);
    printf("Mas barato: [%d] %.2f\n", codigoMin, min);

    return 0;
}
