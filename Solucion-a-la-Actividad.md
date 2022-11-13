# Objetivo
Considerando dos imágenes en formato "bmp", una mayor a 700 px y otra mayor a 2000 px, aplicarles el efecto de desenfoque. Estas tareas, deben ser paralelizadas y de esta manera comparar el tiempo de ejecución de dichas tarea sin paralelización. Como resultado, se deben generar dos archivos gift con los archivos generados, tomando en cuanta al menos 20 imágenes para cada .

# Desarrollo
Para llevar a cabo esta actividad consideramos 2 imágenes, una de tamaños 1280*895 px y otra de tamaño 2800*1410 px. Una vez elegidas las imágenes se procede a realizar el código en c que nos permita cumplir con los requisitos solicitados por la actividad. 
Este código, consta de una función principal (_main_) como primer punto se importan las librearías necesarias, después se generan y abren los archivos sobre los cuales se van a trabajar (imagen de entrada y salida).
Se lee la cabecera de la imagen de entrada y se copia a la imagen de salida. Continuando leyendo los datos de la imagen de entrada, se le aplica la escala de grises a la dicha imagen.
Por ultimo, mediante un for anidado, se recorre toda la imagen en escala de grises, pixel por pixel, para de esta manera sacar el promedio del pixel de acuerdo al tamaño del arreglo que hayamos definido, donde dicho pixel promediado, se pone en el archivo de salida. 

```c
#include "omp.h"
#include <math.h>
#include <stdio.h>
#include <stdlib.h>

#define NUM_THREADS 1

int main() {
  omp_set_num_threads(NUM_THREADS);
  const double TiempoInicio = omp_get_wtime();

  FILE *image, *outputImage, *lecturas;
  image = fopen("imagen_entrada.bmp", "rb");      // Imagen Imagen de entrada
  outputImage = fopen("imagen_salida.bmp", "wb"); // Imagen Imagen de salida
  int desenfoque = 3; // tamaño del arreglo a promediar
  int mitad = (int)desenfoque / 2;
  long ancho;
  long alto;
  unsigned char r, g, b; // Pixel
  unsigned char *puntero;
  unsigned char xx[54]; // arreglo para la cabecera de la imagen
  int contador = 0;

  for (int i = 0; i < 54; i++) {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage); // Copia cabecera a nueva imagen
  }

  ancho = (long)xx[20] * 65536 + (long)xx[19] * 256 + (long)xx[18];
  alto = (long)xx[24] * 65536 + (long)xx[23] * 256 + (long)xx[22];

  printf("largo img %li\n", alto);
  printf("ancho img %li\n", ancho);

  puntero = (unsigned char *)malloc(alto * ancho * 3 * sizeof(unsigned char));
  unsigned char imgDeEntrada[alto][ancho];
  unsigned char imgDesenfocada[alto][ancho];

  // Se comienza a leer el valor para cada pixel y se procesa para convertirlo a
  // escala de grises, esto facilitará e trabajo para aplicar el efecto de blur
  // a la imagen.
  while (!feof(image)) {
    b = fgetc(image);
    g = fgetc(image);
    r = fgetc(image);

    unsigned char pixel = 0.21 * r + 0.72 * g + 0.07 * b;

    puntero[contador] = pixel;
    puntero[contador + 1] = pixel;
    puntero[contador + 2] = pixel;
    contador++;
  }

  int cont = 0;
  for (int i = 0; i < alto; i++) {
    for (int j = 0; j < ancho; j++) {
      imgDeEntrada[i][j] = puntero[cont];
      cont += 1;
    }
  }
  // Se realiza el efecto de blurring
  for (int i = mitad; i < alto - mitad; i++)
    for (int j = mitad; j < ancho - mitad; j++) {
      int suma = 0;
      for (int x = -mitad; x <= mitad; x++)
        for (int y = -mitad; y <= mitad; y++)
          suma += imgDeEntrada[i + x][j + y];
      imgDesenfocada[i][j] =
          (int)suma /
          (desenfoque * desenfoque); // Se promedia el valor del pixel
    }

  cont = 0;
  for (int i = 0; i < alto; i++) {
    for (int j = 0; j < ancho; j++) {
      puntero[cont] = imgDesenfocada[i][j];
      puntero[cont + 1] = imgDesenfocada[i][j];
      puntero[cont + 2] = imgDesenfocada[i][j];
      cont += 1;
    }
  }

// Se paraleliza la tarea para dar una mayor rapidez
#pragma omp parallel
  {
#pragma omp for schedule(dynamic)
    // Se genera la imagen de salida
    for (int i = 0; i < alto * ancho * 3; ++i) {
      fputc(puntero[i], outputImage);
      fputc(puntero[i + 1], outputImage);
      fputc(puntero[i + 2], outputImage);
    }
  }

  free(puntero);
  fclose(image);
  fclose(outputImage);
  const double tiempoFinal = omp_get_wtime(); // tiempo total de la ejecucion
  printf("tomo (%lf) segundos\n", (tiempoFinal - TiempoInicio));
  return 0;
}
```
NOTA: Para poder generar las 20 imágenes desenfocadas, para las imágenes de entrada, se genero un ciclo for en el código principal, el cual no esta incluido temas de practicidad. 

# Resultado
Se obtuvieron distintas imágenes que presentaban un cierto nivel de desenfoque, tal y como se puede apreciar en la imagen de abajo, hay una diferencia de 19 niveles utilizados para el desenfoque entre una imagen y la otra.
Los resultado en cuanto a tiempo de ejecución fueron muy significativos, a continuación se muestra la comparación de dichos tiempos:
Tiempo imagen 1 sin threads: 13.46 segundos
Tiempo imagen 1 con threads: 4.68 segundos
Tiempo imagen 2 sin threads: 15.27 segundos
Tiempo imagen 2 con threads: 6.2 segundos


###  Imagen 1 sin desenfoque
![1](https://user-images.githubusercontent.com/100893800/201510502-2ebda9ab-53af-4e18-9b9c-84688f77140c.png)
### Imagen 1 con desenfoque                                                
![20](https://user-images.githubusercontent.com/100893800/201510511-8ba0b030-1f97-448e-b6ca-32dea69a0267.png)
### Primer GIF obtenido                                                
![miau](https://user-images.githubusercontent.com/100893800/201512060-384802d7-52aa-4ca9-92bc-bf412b175509.gif)
### Imagen 2 sin desenfoque                                                     
![1](https://user-images.githubusercontent.com/100887194/201510686-4edb4787-07d5-4087-9512-5f68d7313947.jpg)
### Imagen 2 con desenfoque         
![20](https://user-images.githubusercontent.com/100887194/201510690-283986e5-9127-4ee7-a9cd-b408cda774be.jpg)
### Segundo GIF obtenido         
![perro](https://user-images.githubusercontent.com/100887194/201512113-efea4608-d535-47f3-9c10-06cfe62aa31b.gif)
         

# Conclusiones
Con esta actividad notamos que el uso de la paralelización y el numero de threads usados contribuye en gran medida a lograr hacer más eficiente el procesamiento de la imagen junto con el efecto de desenfoque, esto cuando lo comparamos con los tiempos empleados si no hacemos uso de la paralelización. Esto demuestra que es una herramienta muy poderosa que puede ahorrar mucho tiempo al ejecutar determinadas tareas.