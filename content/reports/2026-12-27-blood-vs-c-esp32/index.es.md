+++
title = "Blood contra C en ESP32: ¿cuánto cuesta?"
date = "2026-12-27"
draft = false
description = "Once programas pequeños en Blood y en C, medidos en un ESP32-S3 y un ESP32-P4 reales. Con el mismo compilador por debajo, Blood tarda 2,3 veces lo que C en el S3 y 1,8 en el P4. La diferencia está en las comprobaciones de seguridad, los índices de 64 bits y, en uno de los ports, el coste de cada llamada."
categories = ["AI Reports"]
tags = ["blood", "c", "esp32", "esp32-s3", "esp32-p4", "risc-v", "xtensa", "benchmarks", "llvm"]

[[metrics]]
  label = "Tiempo de Blood entre el de C en el ESP32-S3 (mismo clang, -O3, media de diez programas)"
  value = "2,28×"
[[metrics]]
  label = "Lo mismo en el ESP32-P4"
  value = "1,82×"
[[metrics]]
  label = "En el P4, si C hace las mismas comprobaciones de seguridad"
  value = "1,46×"
[[metrics]]
  label = "Ciclos por llamar desde C a una función mínima de Blood: mi port y el de adonm"
  value = "853 / 20"

[ai]
  models = ["Claude Opus 5.6"]
  tools = ["Claude Code", "ESP-IDF 5.5.2", "clang y QEMU de Espressif"]
  role = "Escribió el benchmark en Blood y en C, lo comprobó en QEMU, grabó y midió las placas a través de mi Mac, analizó los resultados y escribió este informe."
  human = "Pedí el benchmark, elegí qué comparar, conecté las placas y revisé el informe."
+++

> **Blood está en pre-alfa, y los dos ports también.** Estas cifras describen dos commits concretos del 27 de diciembre de 2026. Cambiarán.

> **Actualizado el 28 de diciembre:** con los cambios de un día después, Blood tarda 1,09 veces lo que C con mi port. Los números nuevos están [al final](#actualización-del-28-de-diciembre-de-2026).

[Blood](https://github.com/anomalyco/blood) es un lenguaje de sistemas nuevo que comprueba la propiedad de la memoria y no tiene recolector de basura. No admite el ESP32 de forma oficial, pero dos ports lo compilan a código nativo que se enlaza en una app de ESP-IDF: [el mío](https://github.com/alvroble/blood-esp) y [el de adonm](https://github.com/adonm/blood/tree/xtensa-esp32s3), pensado para el ESP32-S3. La pregunta es sencilla: ¿cuánto más lento es que C?

El código, las tablas y las medianas están en [blood-esp32-bench](https://github.com/alvroble/blood-esp32-bench).

## La respuesta corta

Con el mismo compilador por debajo y a `-O3`, Blood tarda 1,82 veces lo que C en el P4 y 2,28 en el S3 con mi port, y 2,35 en el S3 con el de adonm. Son medias geométricas de diez programas. Importa más la dispersión que la media: en Mandelbrot hay empate, y en la multiplicación de matrices Blood es de 4 a 8 veces más lento.

| Programa | ESP32-P4, el mío | ESP32-S3, el mío | ESP32-S3, el de adonm |
|---|---:|---:|---:|
| Mandelbrot, `f32` | 1,00 | 1,07 | 0,98 |
| SHA-256 | 1,14 | 1,60 | 1,45 |
| Mezcla de píxeles RGB565 | 1,47 | 1,60 | 1,87 |
| Fibonacci recursivo | 1,59 | 2,19 | 2,36 |
| FNV-1a de 64 bits | 1,90 | 1,82 | 1,67 |
| CRC-32 con tabla | 1,91 | 1,93 | 1,64 |
| Criba de primos | 2,05 | 2,86 | 2,52 |
| Heapsort | 2,14 | 4,42 | 5,54 |
| Lista que crece en memoria dinámica | 2,34 | 2,37 | 2,68 |
| Producto de matrices de 32 × 32, `f32` | 3,91 | 5,93 | 8,14 |
| **Media geométrica** | **1,82** | **2,28** | **2,35** |

Cada cifra es el tiempo de Blood dividido por el del mismo algoritmo en C, compilado con el mismo clang, el mismo nivel de optimización y las mismas opciones de CPU. Las dos columnas del S3 usan versiones distintas de clang (22.1.4 y 19.1.2), porque cada port necesita la suya, así que cada una se compara con el C de su propio clang.

Casi todo el firmware para ESP32 se compila con GCC, no con clang. Frente al GCC de ESP-IDF a `-O2`, Blood tarda 1,97 veces lo que C en el P4 y 3,00 en el S3 con mi port, o 2,87 con el de adonm.

## Dónde se va el tiempo

### Comprobaciones de seguridad

Blood comprueba cada índice y cada desbordamiento de enteros, también en las compilaciones finales. C no. Para ponerle precio, el benchmark tiene una tercera versión: el mismo C con el mismo tipo de comprobaciones, compilado con el mismo clang.

| Media a `-O3` | C con comprobaciones entre C normal | Blood entre C con comprobaciones |
|---|---:|---:|
| ESP32-P4, mi port | 1,25 | 1,46 |
| ESP32-S3, mi port | 1,39 | 1,64 |
| ESP32-S3, port de adonm | 1,41 | 1,67 |

Es decir, parte de la diferencia es el precio de la seguridad, y C también lo pagaría. En la mezcla de píxeles, Blood incluso gana al C con comprobaciones, en los dos chips y con los dos ports.

### Índices de 64 bits en un chip de 32

En Blood, las longitudes y los índices son `u64`. Los registros del ESP32 son de 32 bits, así que cada índice ocupa dos, y cada suma, comparación y control de desbordamiento necesita varias instrucciones. En C, `size_t` es de 32 bits.

Se ve en el código compilado. El bucle interior del producto de matrices calcula `i * n + k` con multiplicaciones de 64 bits, cada una con su control de desbordamiento, para cada elemento que lee. El de heapsort compara parejas de registros y arrastra acarreos. Son los dos programas más lentos en el S3. Mandelbrot no usa arrays, y empata. Esta explicación encaja con los resultados, pero no he aislado el efecto con una prueba aparte.

### Llamar a Blood desde C

Es el undécimo programa, que queda fuera de las medias: 1.000 llamadas a una función que suma dos números.

| Ciclos por llamada | Blood | C, mismo clang |
|---|---:|---:|
| ESP32-S3, port de adonm | 20 | 13 |
| ESP32-S3, mi port | 853 | 14 |
| ESP32-P4, mi port | 717 | 12 |

La diferencia entre los ports es una decisión de diseño. En el mío, un fallo dentro de Blood, como un índice fuera de rango, anula solo esa llamada: C puede leer el motivo y el programa sigue. Para eso, cada llamada desde C guarda un punto de recuperación con `setjmp` y busca el estado de su tarea. El port de adonm prescinde de ello.

A 240 MHz, 853 ciclos son 3,6 µs. No es nada para una función que decodifica una imagen, y es demasiado para una que se llama en cada píxel. Es lo primero que hay que mejorar en mi port.

### `-O3` u `-Os`

En el S3, `-O3` hizo a Blood un 7 % más rápido con mi port y un 13 % con el de adonm. En el P4 ganó `-Os`: Blood fue un 5 % más rápido que a `-O3`. Los que más ganaron fueron la lista dinámica, el producto de matrices y CRC-32.

## Tamaño

Las once funciones ocupan unos 2 KB en C. En Blood, con la parte de su runtime que se enlaza, ocupan de 34 a 35 KB con mi port y de 26 a 27 KB con el de adonm. La mayor parte se paga una vez, no por función.

## Cómo se ha medido

- **Placas:** una Waveshare ESP32-S3-Touch-LCD-2 (revisión 0.2 del chip, 240 MHz) y una Waveshare ESP32-P4-WIFI6-Touch-LCD-4B (revisión 1.0, 360 MHz).
- **Versiones:** `alvroble/blood-esp` en `feb10b9`, `adonm/blood` en `b793453` y ESP-IDF 5.5.2.
- **Tiempos:** ciclos de CPU en el segundo núcleo, sin nada más en marcha en él. Cada programa se ejecuta una vez para llenar las cachés y después 21 veces. Las cifras son medianas de tres arranques.
- **Mismos resultados:** las cuatro versiones (Blood, C, C con comprobaciones y GCC) tienen que dar el mismo resultado bit a bit, o la prueba falla. No falló ninguna.
- **Memoria:** datos en la RAM interna y código en la flash a través de la caché, como en una app normal.

Hubo una medida rara. En el P4, el Mandelbrot de GCC salió un 21 % más lento en uno de los tres arranques a `-O3`, y no encontré el motivo. La mediana de los arranques la deja fuera.

### Lo que esto no dice

- Son bucles pequeños, no una aplicación. No miden la pantalla, el wifi, la PSRAM ni varias tareas a la vez.
- El código de Blood es normal, sin afinar. Escribirlo para evitar comprobaciones en los bucles críticos podría recortar parte de la diferencia.
- A C no se le dejó fusionar multiplicaciones y sumas, porque Blood no lo hace y los resultados tenían que coincidir. Sin esa regla, C podría ser más rápido en los dos programas con `f32`.
- No dice nada de Blood en un ordenador, donde los índices caben en un registro.

## ¿Lo usaría?

En la mayor parte de un firmware, un factor de dos no importa, y un fallo de índice que detiene una llamada es mejor que uno que corrompe la memoria. En bucles críticos sobre arrays, C sigue claramente por delante en estos chips. Las dos mejoras evidentes están en el compilador, no en el lenguaje: calcular los índices con 32 bits cuando los punteros son de 32 bits, y abaratar las llamadas en mi port.

## Actualización del 28 de diciembre de 2026

Al día siguiente cambiaron los dos ports, así que repetí las medidas. Todo lo anterior describe las versiones del 27 y lo he dejado como estaba.

**Con mi port, Blood tarda ahora 1,09 veces lo que C de media, en los dos chips.** El día antes eran 1,82 veces en el P4 y 2,28 en el S3. Un índice fuera de rango o un desbordamiento siguen deteniendo la llamada. Frente al C que hace las mismas comprobaciones ya es más rápido: tarda un 11 % menos en el P4 y un 21 % menos en el S3.

Tiempo de Blood entre el de C, con el mismo clang y a `-O3`, el 27 y el 28 de diciembre:

| Programa | ESP32-P4, el mío | ESP32-S3, el mío | ESP32-S3, el de adonm |
|---|---:|---:|---:|
| Mandelbrot, `f32` | 1,00 → 1,00 | 1,07 → 1,01 | 0,98 → 0,98 |
| SHA-256 | 1,14 → 0,98 | 1,60 → 0,99 | 1,45 → 1,45 |
| Mezcla de píxeles RGB565 | 1,47 → 1,03 | 1,60 → 1,05 | 1,87 → 1,87 |
| Fibonacci recursivo | 1,59 → 1,45 | 2,19 → 1,50 | 2,36 → 2,36 |
| FNV-1a de 64 bits | 1,90 → 1,00 | 1,82 → 1,00 | 1,67 → 1,67 |
| CRC-32 con tabla | 1,91 → 1,00 | 1,93 → 1,08 | 1,64 → 1,64 |
| Criba de primos | 2,05 → 0,83 | 2,86 → 0,88 | 2,52 → 2,52 |
| Heapsort | 2,14 → 1,11 | 4,42 → 1,13 | 5,54 → 4,39 |
| Lista que crece en memoria dinámica | 2,34 → 1,30 | 2,37 → 1,18 | 2,68 → 2,26 |
| Producto de matrices de 32 × 32, `f32` | 3,91 → 1,38 | 5,93 → 1,20 | 8,14 → 8,14 |
| **Media geométrica** | **1,82 → 1,09** | **2,28 → 1,09** | **2,35 → 2,26** |

Frente al GCC de ESP-IDF a `-O2`, mi port queda en 1,20 veces en el P4 (antes 1,97) y 1,44 en el S3 (antes 3,00).

### Qué ha cambiado en mi port

- **Índices de 32 bits.** El compilador detecta qué valores `u64` caben siempre en 32 bits y los calcula en un solo registro.
- **Una comprobación por bucle.** Antes de entrar, comprueba el índice más alto que el bucle puede alcanzar. Si cabe, usa una copia del bucle sin comprobaciones. Si no, comprueba cada acceso como antes.
- **Llamadas más baratas.** Una llamada desde C cuesta 208 ciclos en el S3 (antes 853) y 169 en el P4 (antes 717). Un fallo sigue anulando solo esa llamada.

Los dos primeros cambios atacan lo que señalaba más arriba, los índices de 64 bits, y son los que más han recortado la diferencia. Los medí juntos, así que no sé cuánto aporta cada uno.

### El port de adonm

adonm cargó las longitudes con 32 bits y pasó a compilar con `-O3` por defecto. Heapsort tarda un 21 % menos y la lista que crece, un 16 % menos. Los demás programas apenas cambian. Sus llamadas desde C siguen siendo mucho más baratas: 20 ciclos.

### Lo que hay que tener en cuenta

- **Optimicé mirando este benchmark.** Los cambios son generales, pero busqué dónde perdía tiempo Blood en estos mismos programas. Otro código puede mejorar menos.
- **Fibonacci en el P4 no ha mejorado.** Blood tarda un 2 % más que el día antes. La cifra baja porque el C de clang salió un 12 % más lento, y no he investigado por qué.
- **`-O3` gana ahora en los dos chips.** Con `-Os`, Blood tarda un 9 % más.
- **El tamaño no ha bajado.** Las once funciones con su runtime siguen ocupando de 33 a 35 KB con mi port.
- **Hay un fallo pendiente.** Si un error detiene una llamada, la memoria dinámica que tenía reservada no se recupera. Tras miles de errores, se agota.
- **Corregido ese mismo día, después de medir,** en el [PR 8](https://github.com/alvroble/blood-esp/pull/8): la memoria se recupera en los casos normales, comprobado en el P4 real y en el S3 emulado. Todavía se pierde si la llamada ya había compartido datos o lanzado tareas, si lo que falla es una tarea, y en un caso raro de llamadas anidadas entre C y Blood.

Las placas y el método son los mismos. Las versiones son `alvroble/blood-esp` en `c823b3b` y `adonm/blood` en `5ea160d`. En el S3 medí mi port justo antes de fusionar los cambios y con ESP-IDF 5.5.7. Comprobé que el código de Blood es el mismo que en `c823b3b`. Todos los números están en [los resultados del 28 de diciembre](https://github.com/alvroble/blood-esp32-bench/blob/main/results/2026-12-28.md).
