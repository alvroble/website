+++
title = "Bitcoin en Blood: qué mejora respecto a C++ y qué no"
date = "2026-12-28"
draft = true
description = "bitcoin-blood es un nodo de Bitcoin escrito en Blood que coincide con Bitcoin Core en mainnet hasta el bloque 965.000. Qué hace, qué mejora el lenguaje respecto a C++ y en qué sigue por delante Bitcoin Core."
categories = ["AI Reports", "Bitcoin"]
tags = ["bitcoin", "blood", "bitcoin-core", "c++", "memory-safety", "consensus"]

[[metrics]]
  label = "Bloque de mainnet hasta el que las monedas sin gastar coinciden con las de Bitcoin Core"
  value = "965.000"
[[metrics]]
  label = "Scripts de pruebas funcionales de Bitcoin Core que pasa, de los 279 de la v32.2"
  value = "131"
[[metrics]]
  label = "Cortes de luz simulados de los que se recupera"
  value = "5.984"
[[metrics]]
  label = "Avisos de seguridad de Bitcoin Core por corrupción de memoria, de los 32 publicados"
  value = "3"

[ai]
  models = ["Claude Opus 5.6"]
  tools = ["Claude Code", "Blood 0.0.24", "Bitcoin Core v32.2 como referencia"]
  role = "Escribió el port, sus pruebas y las herramientas que lo comparan con Bitcoin Core, y escribió este informe."
  human = "Pedí el port, decidí qué hacer en cada momento y sincronicé las redes públicas en mi Mac."
+++

> **No lo uses con dinero real.** Blood está en pre-alfa, su criptografía no está auditada y nadie ha revisado este código.

[bitcoin-blood](https://github.com/alvroble/bitcoin-blood) es un nodo de Bitcoin escrito en [Blood](https://github.com/anomalyco/blood), un lenguaje de sistemas nuevo que comprueba la propiedad de la memoria y no tiene recolector de basura. La referencia es Bitcoin Core v32.2, que está escrito en C++.

Ha descargado mainnet desde el primer bloque hasta el 965.000 y ha comprobado todos los scripts. El hash de ese bloque y el de todas las monedas sin gastar son los mismos que los de Bitcoin Core.

Eso demuestra que puede seguir las mismas reglas. No demuestra que sea mejor. Este informe mira qué mejora el cambio de lenguaje y qué no.

## Qué hace

- **Valida la cadena:** todas las reglas, desde los primeros bloques hasta Taproot, con reorganizaciones, poda y reindexación.
- **Habla con otros nodos:** los encuentra, descarga y sirve bloques, reenvía transacciones y cifra las conexiones (BIP324).
- **Mantiene un mempool:** con la política de Bitcoin Core, reemplazos, paquetes y estimación de comisiones.
- **Acepta las mismas órdenes:** JSON-RPC, `bitcoin-cli` y plantillas de bloque para mineros.
- **Tiene cartera:** descriptores, los cuatro tipos de dirección, multifirma, PSBT y aumento de comisión.

Son unas 28.700 líneas de Blood sin contar las pruebas. Las firmas no están entre ellas: las comprueba `libsecp256k1`, la misma biblioteca en C que usa Bitcoin Core.

## Qué mejora Blood

### Algunos fallos de memoria no compilan

En mayo de 2026, Bitcoin Core publicó [CVE-2024-52911](https://bitcoincore.org/en/2026/05/05/disclose-cve-2024-52911/), de gravedad alta. Varios hilos comprueban los scripts de un bloque y comparten datos sobre sus transacciones. Si una comprobación fallaba pronto, esos datos podían liberarse mientras un hilo aún los leía. Un minero podía tumbar otros nodos con un bloque preparado para ello. El fallo estuvo ahí desde la versión 0.14 hasta la 29.0.

Está arreglado, y parte de lo que lo mantiene así es el orden de dos declaraciones, con un [comentario que explica por qué](https://github.com/bitcoin/bitcoin/blob/v32.2/src/validation.cpp#L2508-L2514).

El port también comprueba los scripts en varios hilos que comparten esos datos. En Blood, de eso se ocupa el compilador. Este ejemplo pequeño lanza una tarea que lee `data` y después se lleva `data`:

```text
let worker = fork { sum(data) }
let gone = move data
```

Blood 0.0.24 se niega a compilarlo:

```text
rejected live_view: cannot mutate or move `data` while a view of it is still live
```

Tiene límites. La propia documentación de Blood dice que su comprobador de propiedad [todavía acepta algunos programas inseguros](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md).

### Los errores con números paran el programa

Blood comprueba cada índice y cada suma, resta y multiplicación de enteros, también en las versiones optimizadas. En C++, un entero sin signo que se desborda vuelve a cero y el programa sigue.

[CVE-2026-117346](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/) enseña la diferencia. Bitcoin Core guardaba las posiciones de sus archivos de deshacer en números de 32 bits. Pasados los 4 GiB, la posición volvía al principio y los datos nuevos podían escribirse encima de los antiguos.

El port tiene el mismo límite de 32 bits. Llevé un archivo de deshacer hasta los 4 GiB y pasó esto:

```text
blood trap: integer_overflow in chain:chain.files_note at lib/chain/files.blood:44
```

Se para antes de escribir encima de nada. Es mejor que un archivo dañado, pero sigue siendo un nodo que se para, y Bitcoin Core v32.2 ya ha arreglado la causa usando posiciones de 64 bits. Hoy, en esto va por delante Bitcoin Core.

Las conversiones entre tipos de enteros no se comprueban: en Blood, un número que no cabe se recorta sin avisar.

### Las reglas no pueden abrir archivos

Cada paquete del port declara qué puede usar. Las reglas de consenso y el intérprete de scripts no declaran nada: ni archivos, ni red, ni reloj. Añadí a las reglas de consenso una función que abre un archivo, y el compilador la rechazó:

```text
cannot provide `std.sys.SystemFs`: package does not declare capability `.Fs`
```

Una función todavía puede pedir acceso a los archivos a quien la llama, pero entonces lo dice su firma. En C++, cualquier función puede abrir un archivo sin que nada en su firma lo muestre. El código en C de `libsecp256k1` queda fuera de este control.

### Los cortes de luz son una prueba más

Blood puede cambiar el disco por uno simulado. Una prueba corta la luz en cada escritura, 187 puntos en dos situaciones, con 32 resultados distintos para los datos que aún no estaban a salvo. La cadena se recupera en los 5.984 casos, y la prueba se ejecuta con todas las demás.

Bitcoin Core también prueba esto, con [nodos reales que se caen al azar](https://github.com/bitcoin/bitcoin/blob/v32.2/test/functional/feature_dbcrash.py). La diferencia es que aquí le toca a cada escritura, aunque en una cadena de solo unos pocos bloques.

## Qué no arregla el lenguaje

Bitcoin Core ha publicado [32 avisos de seguridad](https://bitcoincore.org/en/security-advisories/). Por sus descripciones, cuento tres de corrupción de memoria: el de arriba, uno en una [biblioteca de UPnP](https://bitcoincore.org/en/2024/07/03/disclose_upnp_rce/) y uno en el [código del proxy SOCKS](https://bitcoincore.org/en/2019/11/08/CVE-2017-18350/). Otros cuatro son desbordamientos de enteros. En dos de ellos el nodo se caía, y en Blood también se pararía.

Los otros 25 tratan sobre todo de gastar demasiada memoria o procesador, o de lógica equivocada. Un lenguaje nuevo no evita eso. El más grave de todos, [CVE-2018-17144](https://bitcoincore.org/en/2018/09/20/notice/), permitía crear bitcoins de la nada porque faltaba una comprobación. El port está a salvo solo porque copia esa comprobación.

## Dónde va por delante Bitcoin Core

- **Confianza.** Bitcoin Core lleva desde 2009 revisándose, recibiendo ataques y corrigiéndose. El port lo ha escrito una IA en días y nadie lo ha revisado.
- **El riesgo de ser distinto.** Si un nodo no está de acuerdo con el resto sobre un solo bloque, se queda en otra cadena. Una segunda implementación añade ese riesgo, sea cual sea su lenguaje.
- **El compilador.** Los de C++ llevan décadas de uso. Blood está en pre-alfa y cambia con cada versión.
- **Sus propias defensas.** Las pruebas automáticas de Bitcoin Core buscan errores de memoria, carreras entre hilos y desbordamientos con compilaciones especiales, y tiene más de cien pruebas de fuzzing.
- **Criptografía.** Salvo para las firmas, el port usa la biblioteca estándar de Blood para los hashes y el cifrado. No está auditada.
- **Funciones.** El port no tiene Tor, I2P, proxies, filtros de bloques, ZMQ, REST ni interfaz gráfica. Su cartera no entiende miniscript ni MuSig2.

## ¿Es más rápido?

**[PENDIENTE: velocidad frente a Bitcoin Core v32.2 en el mismo ordenador, con los mismos bloques y opciones, cuando acabe el trabajo de repartir la validación entre más núcleos. Si no se mide, este apartado lo dirá.]**

## Cómo se ha comprobado

- **Redes públicas:** signet hasta el bloque 320.000, testnet4 hasta el 150.000 y mainnet hasta el 965.000, comprobando todos los scripts. En las tres, el hash del bloque y el de las monedas sin gastar coinciden con los que trae el código de Bitcoin Core.
- **Las pruebas de Bitcoin Core:** pasan 131 de sus 279 scripts de pruebas funcionales, sin cambiar las pruebas. No se comprueba lo que buscan en el registro de Bitcoin Core. **[PENDIENTE: confirmar con la versión final.]**
- **Casos al azar:** dos herramientas inventan scripts, transacciones y bloques y comparan lo que responden los dos programas. **[PENDIENTE: número de casos y de diferencias.]**
- **Sus propias pruebas:** pasan las 126 en Linux, en el [commit 77fb977](https://github.com/alvroble/bitcoin-blood/commit/77fb977).

Nada de esto demuestra que los dos programas coincidan siempre. Demuestra que no queda ninguna diferencia en lo que se ha comparado.

## ¿Lo usaría?

Para aprender, para experimentar y como segunda opinión sobre las reglas de Bitcoin Core, sí. Para guardar dinero, no.

Lo que añade Blood es real, pero limitado: el compilador detecta algunos tipos de error que C++ deja pasar, o el programa se para antes de que hagan más daño. La mayor parte de lo que hace seguro a Bitcoin Core no es el lenguaje. Son los años de revisión, y el port no los tiene.
