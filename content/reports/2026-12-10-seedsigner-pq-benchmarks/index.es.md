+++
title = "Firmas post-cuánticas en SeedSigner: un primer vistazo"
date = "2026-12-10"
draft = false
description = "El benchmark de Blockstream de firmas basadas en hash para carteras hardware, ejecutado para SeedSigner. Una prueba preliminar en una Raspberry Pi 3 Model B firma todos los esquemas en 0,14 a 5,4 segundos; las cifras de la Pi Zero son proyecciones."
categories = ["AI Reports", "Bitcoin"]
tags = ["bitcoin", "seedsigner", "post-quantum", "slh-dsa", "sphincs", "shrincs", "xmss", "benchmarks", "raspberry-pi"]

[[metrics]]
  label = "Firma SLH-DSA-SHA2-128s, medida en una Pi 3 Model B (preliminar)"
  value = "5,39 s"
[[metrics]]
  label = "Bloques SHA-256 por firma SLH-DSA, cifra exacta"
  value = "2.218.201"
[[metrics]]
  label = "Proyección: más rápida que los microcontroladores de 70–240 MHz"
  value = "~10×"
[[metrics]]
  label = "Esquemas idénticos bit a bit a los vectores de referencia publicados"
  value = "5 / 5"
+++

> **Trabajo experimental.** Nada de esto forma parte de ninguna versión de SeedSigner, y nada de esto propone un esquema post-cuántico para Bitcoin.

En agosto de 2026 Blockstream [midió firmas post-cuánticas basadas en hash en carteras hardware](https://blog.blockstream.com/hardware-wallets-post-quantum-signatures/). Probaron Jade Plus, Trezor Safe 3/5/7, BitBox02 Nova y Ledger Nano gen5/S+. Su conclusión: los dispositivos actuales pueden generar firmas SLH-DSA, SPHINCS+ y SHRINCS, aunque en microcontroladores de 70–240 MHz algunas tardan minutos.

Este informe se hace la misma pregunta para SeedSigner. SeedSigner es otro tipo de dispositivo: una Raspberry Pi Zero (Broadcom BCM2835, un núcleo ARM1176JZF-S a 1 GHz, 512 MB de RAM) con Linux y Python. No tiene hardware para SHA-256. Pero su reloj es varias veces más rápido que el de un microcontrolador típico de cartera, tiene RAM de sobra y un OpenSSL de sistema con ensamblador ARM escrito a mano para SHA-256.

El benchmark está en [`tools/pq_bench`](https://github.com/alvroblaw/seedsigner/tree/feature/pq-signatures/tools/pq_bench), en la rama [feature/pq-signatures](https://github.com/alvroblaw/seedsigner/tree/feature/pq-signatures) de mi fork de SeedSigner. Usa el mismo código C de referencia y los mismos esquemas que el benchmark de Blockstream (SLH-DSA-SHA2-128s, SPHINCS+ 2^40, SHRINCS-L con swn=96 y swn=140, SHRINCS-B y XMSS 2^10, en modo en frío), y sus claves y firmas coinciden bit a bit con los vectores de prueba de referencia publicados. SeedSigner OS elimina `tools/` de sus imágenes, así que nada de esto llega a un dispositivo.

> **Estado de las cifras: preliminar.** Las únicas cifras en hardware real por ahora vienen de una **Raspberry Pi 3 Model B**, una de las placas que SeedSigner soporta, porque era la que tenía a mano. Llevaba Raspberry Pi OS, no SeedSigner OS, y la compilación de la librería para Pi Zero. **Las cifras de la Pi Zero son proyecciones, no mediciones**: número de bloques SHA-256 × un coste estimado por bloque. Las cifras del resto de dispositivos son datos publicados. Probaré todas las placas que soporta SeedSigner a medida que consiga el hardware; consulta el [plan de pruebas de hardware](#plan-de-pruebas-de-hardware).

{{< pqchart title="Tiempo de firma en frío por esquema y dispositivo" measured="SeedSigner Pi 3 Model B, medido (preliminar)" projected="SeedSigner Pi Zero, proyección" others="Otras carteras hardware, cifras publicadas" axis="Escala logarítmica, segundos. swn=140 no se ejecutó en la Pi 3, así que su fila muestra la proyección." >}}

## Generación de firmas

Modo en frío: cada firma lo recalcula todo desde la semilla, sin árboles en caché. Blockstream midió de la misma forma. Las cifras de los demás dispositivos son datos publicados por [Blockstream](https://blog.blockstream.com/hardware-wallets-post-quantum-signatures/) y, para COLDCARD, por [Coinkite](https://blog.coinkite.com/coldcard-post-quantum-signature-benchmarks/).

| Esquema | Tamaño | **SeedSigner (Pi Zero), proyección** | **SeedSigner (Pi 3 Model B), medido, preliminar** | COLDCARD | Jade Plus | Trezor Safe 3/5/7 | BitBox02 Nova | Ledger Nano gen5/S+ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| SLH-DSA-SHA2-128s | 7.856 B | **~5,1 s** | **5,39 s** | 5,41 s | 52,85 s | 65,31 s | 100,1 s | 120,12 s |
| SPHINCS+ 2^40 | 5.776 B | **~4,0 s** | **4,21 s** | 4,55 s | 43,28 s | 53,45 s | 78,4 s | 94,98 s |
| SHRINCS-L, swn=96 | 1.092 B | **~0,13 s** | **0,145 s** | 0,12 s | 3,31 s | 3,01 s | 5,5 s | 8,04 s |
| SHRINCS-L, swn=140 | 1.092 B | **~30 s** | *aún sin ejecutar* | 11,32 s | 225,63 s | 264,74 s | 334,6 s | 572,78 s |
| SHRINCS-B | 324 B | **~1,4 s** | **1,61 s** | 0,96 s | 21,75 s | 25,82 s | 30,9 s | 41,83 s |
| XMSS 2^10 | 696 B | **~4,5 s** | **4,96 s** | 1,82 s | 57,8 s | 75,63 s | 79,6 s | 118,2 s |

SHRINCS-L con swn=140 hace *overgrinding*: el firmante busca un resumen WOTS+C cuyos dígitos sumen exactamente 140. La longitud de la búsqueda depende del mensaje. Sobre las 100 muestras fijas, cada firma tardó entre 0,06 s y 13,5 s en la máquina de pruebas Neoverse-N1. Las 100 firmas necesitaron **674.680.356 intentos de búsqueda** en total. Las semillas y los mensajes fijan esta carga de trabajo, así que cualquier dispositivo que ejecute las mismas muestras hace el mismo trabajo. En la Neoverse-N1, la compilación para Pi Zero hizo 1,88 M intentos/s.

## Generación de claves

| Esquema | **SeedSigner (Pi Zero), proyección** | **SeedSigner (Pi 3 Model B), medido, preliminar** | COLDCARD | Jade Plus | Trezor Safe 3 | BitBox02 Nova | Ledger Nano gen5/S+ |
|---|---:|---:|---:|---:|---:|---:|---:|
| SLH-DSA-SHA2-128s | **~0,67 s** | **0,688 s** | 0,63 s | 7,06 s | 8,64 s | 12,7 s | 15,82 s |
| SPHINCS+ 2^40 | **~0,66 s** | **0,688 s** | 0,64 s | 7,06 s | 8,64 s | 12,7 s | 15,82 s |
| SHRINCS-L | **~0,13 s** | **0,144 s** | 0,12 s | 1,81 s | 2,35 s | 3,3 s | 6,1 s |
| SHRINCS-B | **~1,4 s** | **1,58 s** | 0,97 s | 18,87 s | 22,8 s | 28,8 s | 40,18 s |
| XMSS 2^10 | **~4,5 s** | **4,98 s** | 1,81 s | 57,78 s | 75,64 s | 79,5 s | 117,85 s |

Blockstream no da cifras de generación de claves para SPHINCS+ 2^40; esas celdas repiten la fila de SLH-DSA, porque la generación de claves de SPHINCS+ hace el mismo trabajo. La generación de claves de SHRINCS cubre solo la mitad con estado (UXMSS), igual que en el benchmark de Blockstream.

## Medido: Raspberry Pi 3 Model B (preliminar)

La primera prueba en hardware real, el 10 de diciembre de 2026, usó la placa que tenía a mano:

| | |
|---|---|
| Placa | Raspberry Pi 3 Model B Rev 1.2 (BCM2837, 4× Cortex-A53, 1,2 GHz nominales; se usó un núcleo) |
| Sistema | Raspberry Pi OS, kernel de 32 bits 5.10.103-v7+, glibc 2.28, Python 3.10.10 |
| Librería | Compilación para Pi Zero (ARMv6, hard-float), hecha en la imagen Bullseye |
| Gobernador de CPU | `ondemand` |
| Corrección | La autoprueba de SHA-256 y los 5 KAT de referencia pasaron en la placa |

Tres iteraciones en frío por operación, con OpenSSL para SHA-256:

| Esquema | Gen. de claves | Firma | Verificación | Bloques SHA-256 por firma |
|---|---:|---:|---:|---:|
| SHRINCS-L (swn=96) | 144,1 ms | 144,7 ms | 0,6 ms | 52.189 |
| SHRINCS-B | 1,58 s | 1,61 s | 5,8 ms | 581.566 |
| SPHINCS+ 2^40 | 688,0 ms | 4,21 s | 4,0 ms | 1.707.234 |
| SLH-DSA-SHA2-128s | 688,0 ms | 5,39 s | 5,8 ms | 2.218.170 |
| XMSS 2^10 | 4,98 s | 4,96 s | 2,8 ms | 1.671.980 |

Las iteraciones variaron menos de un 0,5 %. SHA-256 en bruto fue a **2,27 µs por bloque con OpenSSL** y a 3,10 µs con el código C portable, así que con OpenSSL se firma alrededor de **1,3× más rápido**:

| Firma, una ejecución en frío | C portable | OpenSSL | Mejora |
|---|---:|---:|---:|
| SHRINCS-L (swn=96) | 186,2 ms | 144,0 ms | 1,29× |
| SHRINCS-B | 2,07 s | 1,58 s | 1,31× |
| SPHINCS+ 2^40 | 5,51 s | 4,21 s | 1,31× |
| SLH-DSA-SHA2-128s | 7,05 s | 5,39 s | 1,31× |
| XMSS 2^10 | 6,38 s | 4,99 s | 1,28× |

Qué se puede sacar de esto y qué no:

- **El modelo de coste se cumple.** El tiempo de firma dividido entre bloques × 2,27 µs da 1,07 para SLH-DSA y 1,09 para SPHINCS+, cerca del 1,02–1,03 medido en la Neoverse-N1.
- **La Pi 3 fue más lenta de lo esperado.** A 2,27 µs por bloque en un núcleo de 1,2 GHz nominales, SHA-256 tardó unos 2.700 ciclos por bloque, más de lo que necesita el código ARM de OpenSSL en un núcleo en orden. La prueba no registró el reloj real. El gobernador `ondemand` o un recorte por bajo voltaje pueden haber mantenido el núcleo por debajo de 1,2 GHz. Las próximas pruebas registrarán `vcgencmd measure_clock arm` y `vcgencmd get_throttled`.
- **No es un resultado de la Pi Zero.** Un Cortex-A53 debería ser más rápido por ciclo que el ARM1176 de la Pi Zero, así que las proyecciones de la Pi Zero siguen siendo estimaciones hasta que se mida una Pi Zero.
- **swn=140 no se ejecutó.** La prueba `all` por defecto se salta la muestra de 100 firmas con búsqueda; `--swn140-iters 100` la añade.

Los resultados en bruto están en [`tools/pq_bench/results/rpi3b-raspios-armv7l.json`](https://github.com/alvroblaw/seedsigner/blob/feature/pq-signatures/tools/pq_bench/results/rpi3b-raspios-armv7l.json).

## Plan de pruebas de hardware

El plan es probar todas las placas que SeedSigner soporta o a las que se está portando, a medida que consiga el hardware. Las placas Raspberry Pi son aquellas para las que SeedSigner OS genera imágenes:

| Placa | Imagen de SeedSigner OS | Compilación de la librería | Estado |
|---|---|---|---|
| Raspberry Pi Zero | `pi0` | `pi0` | prevista |
| Raspberry Pi Zero W | `pi0` | `pi0` | prevista |
| Raspberry Pi Zero 2 W | `pi02w` | `pi02w` | prevista |
| Raspberry Pi 3 Model B | `pi02w` | `pi0`, `pi02w` | **prueba preliminar hecha** (Raspberry Pi OS, compilación `pi0`) |
| Raspberry Pi 2 Model B | `pi2` | `pi0` | prevista |
| Raspberry Pi 4 Model B | `pi4` | `pi0` | prevista |

Los microcontroladores son los objetivos del port de SeedSigner a MicroPython: el ESP32-P4 es su objetivo inicial, y el ESP32-S3 y el RP2350 son candidatos para una SeedSigner reducida y de bajo coste, como se describe en el [benchmark de kdmukai-bot](https://kdmukai-bot.github.io/post-quantum-signature-benchmarks/):

| Chip | Núcleo | Estado |
|---|---|---|
| ESP32-P4 | RISC-V de doble núcleo, 400 MHz | previsto; necesita un port de firmware |
| ESP32-S3 | Xtensa LX7 de doble núcleo, 240 MHz | previsto; necesita un port de firmware |
| RP2350 | Cortex-M33 de doble núcleo (o RISC-V Hazard3), 150 MHz | previsto; necesita un port de firmware |

Estos chips no ejecutan Linux, así que ni `run_on_device.sh` ni el arnés de Python con `ctypes` funcionan en ellos. El código C incluido y los KAT de referencia se aprovechan sin cambios. Cada chip necesita un pequeño arnés en firmware que ejecute la misma carga: las mismas semillas, los mismos mensajes y el modo en frío, comprobando los KAT en el dispositivo antes de que cuente ningún tiempo. En estos chips lo que más importa es cómo se calcula SHA-256: los tres tienen un acelerador hardware de SHA-256, así que cada uno se medirá con SHA-256 por software y por hardware.

Para cada placa Raspberry Pi, la prueba final:

- usará una imagen de desarrollo de SeedSigner OS, para que el kernel, glibc y OpenSSL sean los que distribuye SeedSigner;
- ejecutará la compilación `pi0` y, donde la placa lo permita, la `pi02w` (optimizada para Cortex-A53);
- incluirá la muestra de 100 firmas con swn=140 (`--swn140-iters 100`);
- registrará el reloj real de la CPU y el estado de recorte.

Como referencia, [un benchmark independiente de kdmukai-bot](https://kdmukai-bot.github.io/post-quantum-signature-benchmarks/) midió la firma SLH-DSA-SHA2-128s en 5,03 s en una Pi Zero y en 2,48 s en una Pi Zero 2 W, con su propia implementación. La cifra de la Pi Zero está cerca de la proyección de arriba.

## En qué se va el tiempo

Todos los esquemas de aquí son firmas basadas en hash, y casi todo el coste es la compresión SHA-256 (un bloque de 64 bytes cada vez). La librería pasa cada bloque por una única función de reparto y los cuenta. Eso da cifras de trabajo exactas que no dependen del dispositivo:

{{< bars title="Bloques SHA-256 por firma" >}}
SHRINCS-L swn=140 (media) | 6798986 | 6.798.986
SLH-DSA-SHA2-128s | 2218201 | 2.218.201
SPHINCS+ 2^40 | 1707215 | 1.707.215
XMSS 2^10 | 1672013 | 1.672.013
SHRINCS-B | 581216 | 581.216
SHRINCS-L swn=96 | 52175 | 52.175
{{< /bars >}}

| Operación | Bloques SHA-256 | Medido ÷ (bloques × tiempo por bloque)¹ |
|---|---:|---:|
| Firma SLH-DSA-SHA2-128s | 2.218.201 | 1,02 |
| Firma SPHINCS+ 2^40 | 1.707.215 | 1,03 |
| Gen. de claves SLH-DSA / SPHINCS+ | 292.352 | 1,02 |
| Gen. de claves / firma XMSS 2^10 | 1.671.164 / 1.672.013 | 1,20 |
| Gen. de claves / firma SHRINCS-B | 582.627 / 581.216 | 1,10 |
| Gen. de claves / firma SHRINCS-L swn=96 | 52.251 / 52.175 | 1,11 |
| Firma SHRINCS-L swn=140 (media) | 6.798.986 | 1,95 |
| Verificación (cualquier esquema) | 121 – 2.197 | menos de 1 ms |

¹ Compilación para Pi Zero en la Neoverse-N1 en modo AArch32, con OpenSSL. 1,00 significaría hashing puro; todo lo que pase de ahí es trabajo fuera de la función de compresión.

La familia SPHINCS es hashing puro. Los esquemas con estado añaden un 10–20 % de trabajo extra por el manejo de direcciones y la gestión de los árboles. El bucle de búsqueda de swn=140 casi duplica el coste: cada intento copia un contexto de hash de 144 bytes, expande el resumen a dígitos en base 4 y los suma, todo para una sola compresión.

Así que en cualquier dispositivo, tiempo de firma ≈ bloques × tiempo por bloque × ese factor de trabajo extra. La columna de proyección de la Pi Zero usa:

- **Tiempo por bloque: unos 2,25 µs.** El módulo [`sha256-armv4`](https://github.com/openssl/openssl/blob/master/crypto/sha/asm/sha256-armv4.pl) de OpenSSL documenta unos 2.250 ciclos por bloque de 64 bytes en un núcleo ARM de una sola emisión (Xscale PXA250). El ARM1176 de la Pi Zero también es de una sola emisión. A 1 GHz eso son unos 2,25 µs. Es la suposición más débil de todo el informe. El pipeline de 8 etapas del ARM1176 podría ser más rápido o más lento en decenas de puntos porcentuales, y `pq_bench.py hash` mide la cifra real en segundos.
- **Factores de trabajo extra** como los medidos arriba. Un núcleo en orden puede mostrar *más* trabajo extra que la Neoverse-N1, que ejecuta fuera de orden, así que la proyección de swn=140 en particular podría quedarse corta.

La proyección dice que un ARM1176 a 1 GHz con un buen SHA-256 por software firma todos los esquemas en segundos, aproximadamente **10× más rápido que los microcontroladores de 70–240 MHz** de la tabla de Blockstream. Esa afirmación necesita la columna medida.

## Qué determina la velocidad de SeedSigner

SeedSigner no tiene hardware para SHA-256, así que su velocidad depende de tres cosas:

1. **Un núcleo de propósito general mucho más rápido.** 1 GHz, frente a los 70–240 MHz de los dispositivos de la tabla de Blockstream.
2. **El ensamblador ARM de OpenSSL para SHA-256.** SeedSigner OS ya incluye `libcrypto` para el módulo `ssl` de Python, y la librería carga `SHA256_Transform` de ahí en tiempo de ejecución. El camino en C portable queda como alternativa y como comprobación cruzada. En la Neoverse-N1 en modo de 32 bits, el camino de OpenSSL fue solo un 7 % más rápido que el código de gcc (0,270 frente a 0,290 µs por bloque). Las notas de OpenSSL hablan de unas 2× sobre versiones antiguas de gcc en núcleos de una sola emisión, así que la cifra real de la Pi Zero es una pregunta abierta que `pq_bench.py compare` responde en el dispositivo.
3. **RAM de sobra** (512 MB). Ningún esquema se acerca a necesitar un manejo especial de memoria, a diferencia de los microcontroladores con unos pocos kilobytes de pila.

Por qué swn=140 es el caso lento: el bucle de búsqueda es C genérico construido sobre un contexto SHA-256 genérico, así que cada intento paga una copia del contexto y una expansión de dígitos además de una compresión. Un bucle especializado (relleno precalculado, sin copia del contexto, suma de dígitos sobre las palabras de salida) es la siguiente optimización obvia para SeedSigner. No cambiaría ningún resultado.

## Comprobación de los resultados

La velocidad no sirve de nada si las firmas están mal. `pq_bench.py selftest` y `tests/test_pq_bench.py` comprueban, en cada compilación:

- **Vectores de referencia que coinciden bit a bit.** Para la semilla `00 01 … 1f` y el mensaje `"abc"`, los cinco esquemas reproducen las claves públicas y los hashes de firma publicados para este código de referencia, que se obtuvieron con el C de referencia en x86-64.
- **Una comprobación FIPS 205 independiente.** La firma SLH-DSA-SHA2-128s es idéntica byte a byte a la de [`slh-dsa`](https://github.com/colinxu2020/slhdsa) 0.2.5, una implementación de FIPS 205 en Python puro sin relación con esta, y esa librería verifica la nuestra.
- **Acuerdo entre implementaciones.** SHA-256 en C portable y con OpenSSL coinciden en todas las longitudes de entrada de 0 a 200 bytes, y producen KAT idénticos.
- **Rechazo de manipulaciones y formatos erróneos.** Cambiar un solo bit de cualquier firma hace fallar la verificación, igual que las firmas SHRINCS recortadas o ampliadas entre 1 y 17 bytes, y un swn incorrecto.
- **Comportamiento con estado.** La q de SHRINCS avanza y la siguiente firma es 16 bytes más larga. XMSS avanza su índice de hoja y la siguiente firma es distinta y se verifica.
- **El propio binario ARMv6.** La compilación para Pi Zero (`Tag_CPU_arch: v6KZ`, VFPv2, hard-float, glibc ≥ 2.25 cuando se compila en la imagen Bullseye por defecto) pasa todos los KAT en silicio real en modo AArch32, no en un emulador. Se verificaron las 100 firmas swn=140 de cada ejecución.

## Conclusiones

- **SeedSigner puede firmar con todos los esquemas que midió Blockstream, en frío, en pocos segundos.** Una prueba preliminar en una Raspberry Pi 3 Model B midió 0,14–5,4 s para todos los esquemas; las proyecciones de la Pi Zero están en el mismo rango. La excepción es el *overgrinding* de SHRINCS-L a swn=140, con una proyección de unos 30 s de media. En un firmante sin estado que se usa unas pocas veces al año, eso no es un problema.
- **El límite es el software, no el silicio.** El coste de CPU de SeedSigner es, en esencia, la velocidad de SHA-256. Eso lo hace fácil de predecir, y fácil de mejorar con un bucle de búsqueda dedicado o una función de cadena WOTS.
- **Lo que esto no cubre**, igual que el artículo de Blockstream: elegir un esquema post-cuántico para Bitcoin, cualquier cambio de consenso, y la gestión del estado de los esquemas con estado (XMSS, SHRINCS). La gestión del estado importa aún más en SeedSigner, un dispositivo sin estado que por diseño lo olvida todo al apagarse. Una clave basada en hash con estado en SeedSigner necesitaría guardar ese estado fuera del dispositivo (en la tarjeta SD o en el coordinador), con todos los riesgos de reutilización que eso conlleva. La alternativa sin estado de SHRINCS, la mitad parecida a SPHINCS+ que no se ha medido aquí, encaja de forma natural en un firmante sin estado.

## Cómo reproducirlo

```sh
cd tools/pq_bench
make && python3 pq_bench.py selftest
python3 pq_bench.py all --iters 10 --swn140-iters 100 --json results.json
python3 pq_bench.py table --json results.json

# on a SeedSigner OS dev image (SSH as root@seedsigner.local):
./run_on_device.sh root@seedsigner.local all --iters 3 --swn140-iters 100 --json results.json
```

Para añadir una placa, ejecuta `tools/pq_bench/run_on_device.sh` contra ella. Tarda menos de 10 minutos con `--swn140-iters 0`, y alrededor de una hora con la muestra de 100 firmas swn=140 de Blockstream. Luego pega la salida de `pq_bench.py table`.

Los resultados en bruto de las pruebas de este informe están en [`tools/pq_bench/results/`](https://github.com/alvroblaw/seedsigner/tree/feature/pq-signatures/tools/pq_bench/results). Tiempos en la Neoverse-N1, para que conste. Es un núcleo de servidor, mucho más rápido que una Pi Zero: estas pruebas demuestran que el binario para Pi Zero funciona y alimentan el modelo de coste; no son resultados de SeedSigner.

| Esquema | AArch64 nativo, OpenSSL (instrucciones SHA-2) | Compilación Pi Zero en AArch32, OpenSSL | Compilación Pi Zero en AArch32, C portable |
|---|---:|---:|---:|
| Firma SLH-DSA-SHA2-128s | 135 ms | 612 ms | 656 ms |
| Firma SPHINCS+ 2^40 | 108 ms | 477 ms | 500 ms |
| Firma SHRINCS-L swn=96 | 3,9 ms | 15,6 ms | 16,2 ms |
| Firma SHRINCS-L swn=140 | 1,15 s | 3,59 s | — |
| Firma SHRINCS-B | 42 ms | 172 ms | 179 ms |
| Firma XMSS 2^10 | 170 ms | 543 ms | 564 ms |

**Fuentes:** [benchmark de Blockstream](https://blog.blockstream.com/hardware-wallets-post-quantum-signatures/) · [cifras de COLDCARD (Coinkite)](https://blog.coinkite.com/coldcard-post-quantum-signature-benchmarks/) · [benchmark de kdmukai-bot](https://kdmukai-bot.github.io/post-quantum-signature-benchmarks/) · [rama de SeedSigner](https://github.com/alvroblaw/seedsigner/tree/feature/pq-signatures). Código experimental: no lo uses nunca con fondos.
