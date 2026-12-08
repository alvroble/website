+++
title = "Firmando una transacción de Bitcoin resistente a la computación cuántica con una SeedSigner (sin soft fork)"
date = "2026-12-08"
draft = false
categories = ["Desarrollo", "Bitcoin"]
tags = ["bitcoin", "seedsigner", "sparrow", "pqsb", "quantum", "psbt"]
description = "He gastado monedas de una bóveda PQSB resistente a ordenadores cuánticos en testnet5 con una SeedSigner air-gapped y Sparrow. Qué he construido, cómo es un gasto y por qué todavía no es práctico."
+++

Esta semana he gastado monedas de una bóveda resistente a ordenadores cuánticos en testnet5 ([aquí está la transacción](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13)). Las claves no salieron de una SeedSigner air-gapped, Sparrow hizo de coordinador y todo pasó de uno a otro con códigos QR.

El esquema es [PQSB (Practical Quantum Safe Bitcoin)](https://github.com/EspressoSystems/PQSB), un paper con su implementación de Espresso Systems. Lo que me llamó la atención es que funciona en Bitcoin tal y como es hoy, con los opcodes que ya tenemos. Quería ver qué tal se usa con un monedero hardware de verdad, así que me puse a construirlo.

En este artículo, una "bóveda" (vault) es una salida PQSB: una dirección P2WSH que parece una más, pero cuyo script es el candado de PQSB. Cada bóveda solo se puede gastar una vez. La SeedSigner deriva todas las bóvedas a partir de la semilla, un nivel de seguridad y un número de bóveda, así que con tus palabras semilla tienes copia de todas.

Funciona, y me lo he pasado muy bien con ello. Pero no creo que sea práctico todavía, y en este artículo quiero explicar por qué: qué he construido, cómo es un gasto paso a paso y los problemas que me he ido encontrando.

**Importante: esto no está auditado. Solo lo he usado en redes de prueba, no lo uses con dinero real, por favor.**

![Las pantallas de PQSB en la SeedSigner: exportar la bóveda, elegir el nivel, revisar el gasto y el progreso de la búsqueda](images/seedsigner-pqsb-screens.png)

## Por qué no hace falta un soft fork

Casi todas las propuestas para proteger Bitcoin de los ordenadores cuánticos necesitan opcodes nuevos o un tipo de salida nuevo, o sea, un soft fork. PQSB solo usa opcodes que ya funcionan en scripts SegWit v0: `OP_HASH160`, `OP_RIPEMD160`, `OP_PICK`, `OP_ROLL`, `OP_SIZE`, `OP_CHECKSIGVERIFY` y `OP_CODESEPARATOR`. Usa las comprobaciones de firmas ECDSA de una forma un poco rara: no para demostrar que tienes una clave, sino para obligar a que la transacción tenga una propiedad especial que solo el dueño puede encontrar.

Voy a intentar explicar cómo funciona con la versión SegWit, que es la que he usado:

1. Al crear una bóveda, el firmante genera 79 números secretos. Cada uno se convierte en una "apertura" de un solo uso, que es una firma ECDSA con un nonce fijo y público (su r ocupa solo 21 bytes). El script solo guarda el HASH160 de cada apertura. Y como es P2WSH, nadie ve el script hasta que se gastan las monedas.
2. Para gastar, el witness revela 9 de esas aperturas. Para cada una incluye además una segunda firma T y dos claves públicas, y el script hace cuatro comprobaciones ECDSA contra los sighashes de la transacción. Con `OP_CODESEPARATOR` la misma transacción da diez sighashes distintos. Luego `OP_SIZE` comprueba que cada T mide exactamente 58 o 59 bytes. Una firma normal ocupa unos 71 bytes, así que una tan corta solo sale cuando el sighash y el secreto encajan de una forma muy concreta.
3. El firmante conoce los 79 secretos, así que puede comprobar muy rápido si una transacción funciona con 9 de ellos. Va cambiando `nLockTime` y `nSequence`, que no afectan a nada más, hasta que una funciona. En el nivel 64 hacen falta unos 57.000 intentos de media.
4. Ahora, el atacante. Un ordenador cuántico podría romper cualquier clave ECDSA, pero cuando el gasto está en la mempool el atacante solo conoce esas 9 aperturas. Para robar las monedas necesita otra transacción, que le pague a él, que también funcione con las mismas aperturas. Según el paper, la probabilidad es como mucho 2^-nivel por intento, así que unos 2^64 intentos en el nivel 64 y 2^80 en el nivel 80. Esto depende de hashes y de trabajo, no de logaritmos discretos.
5. Al final el script también comprueba una clave normal con `OP_CHECKSIG`, así que frente a atacantes clásicos no es más débil que una salida normal.

El gasto también cumple las reglas estándar de retransmisión de P2WSH: el script ocupa 1.985 bytes, hay 51 elementos en el witness y ninguno pasa de 80 bytes. Así que cualquier nodo de Bitcoin Core lo retransmite con la configuración por defecto y no hace falta mandárselo a un minero. Por eso solo he hecho la versión SegWit. La versión legacy de PQSB usa scripts desnudos de unos 10 KB que los nodos no retransmiten, así que tendría que incluirla un minero directamente.

## Dónde está el trabajo cuántico en Bitcoin, y dónde encaja PQSB

En diciembre de 2026 no hay nada resistente a la computación cuántica activo en Bitcoin, y todas las propuestas oficiales siguen siendo borradores. Pero los últimos días han sido movidos:

- El BIP 360 (P2MR, Pay to Merkle Root), de Hunter Beast, Ethan Heilman e Isabel Foxen Duke, se [publicó en el repositorio de BIPs en febrero](https://www.forbes.com/sites/digital-assets/2026/02/23/bitcoin-took-its-first-step-against-quantum-computers/). Es como Taproot sin el key path: la salida solo se compromete con una raíz de Merkle de scripts, así que no hay ninguna clave pública on-chain mientras tienes las monedas. Esto resuelve el problema de la exposición prolongada, pero no el momento en que gastas y tu clave está en la mempool. Para eso hacen falta firmas post-cuánticas, y eso va en otros BIPs.
- El BIP 361, [publicado en abril](https://www.theblock.co/news/ecosystems/2026-04-15-bitcoin-researchers-propose-phased-sunset-of-legacy-signatures-to-address-quantum-risks-397556), propone una migración por fases: primero dejar de aceptar pagos nuevos a salidas vulnerables y, años después, invalidar los gastos ECDSA y Schnorr antiguos. Es la más polémica, porque las monedas que no se muevan quedarían congeladas.
- El 2 de diciembre, la NSA, la CISA y la Office of the National Cyber Director [pidieron pasar de inmediato a criptografía post-cuántica](https://bitcoinmagazine.com/news/bitcoin-developers-post-quantum-signatures), por unos hallazgos nuevos que no explicaron.
- El 3 de diciembre, nueve contribuidores de Bitcoin Core (entre ellos Pieter Wuille, Antoine Poinsot, Jonas Nick, Tim Ruffing y Murch) dijeron que las firmas post-cuánticas son ahora su máxima prioridad. Quieren tener borradores de un esquema de firma, su integración en Script y al menos un tipo de salida nuevo antes de que acabe enero de 2027 ([Optech #434](https://bitcoinops.org/en/newsletters/2026/12/04/)). Mike Schmidt, de Brink, dice que [sería opcional y que no se congelarían monedas](https://cryptobriefing.com/brink-quantum-resistant-bitcoin-signatures-opt-in/).
- El 7 de diciembre, Antoine Poinsot publicó el [diseño de ese grupo en Delving Bitcoin](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338). Es un tipo de salida nuevo con un árbol de Merkle de scripts, parecido a P2MR, con dos versiones de hoja. La hoja post-cuántica usa firmas SHRINCS, o SHRINCS junto con P-521. La hoja clásica usa solo P-521, no secp256k1. También hay un "tripwire", un punto de P-521 que desactiva la hoja clásica si alguien demuestra que puede romper curvas elípticas. Los monederos siempre necesitan un camino SHRINCS, y el grupo no se posiciona sobre congelar monedas antiguas. El hilo ya tiene mucha discusión, sobre todo sobre quitar secp256k1, sobre P-521 y sobre el tripwire.
- Las firmas post-cuánticas son grandes. Una firma SHRINCS sin estado ocupa hasta 5.777 bytes y una SLH-DSA 7.856 bytes, aunque una firma SHRINCS con estado puede quedarse en 548 bytes. Comparado con esto, el witness de unos 4 KB de PQSB no es tan exagerado.
- Alrededor del 35,6 % del valor del conjunto de UTXOs (unos 7,16 millones de BTC) ya está en salidas con la clave o el script a la vista ([Optech #434](https://bitcoinops.org/en/newsletters/2026/12/04/)).

Entonces, ¿dónde encaja PQSB en todo esto? Es la única opción que se puede usar hoy en mainnet: no necesita ninguna activación y ya hay gastos PQSB minados. Yo lo veo como un puente para quien quiera protección antes de un soft fork, no como un sustituto. También tiene límites claros. Solo protege las monedas que metes en una bóveda, cada bóveda se usa una vez, las transacciones pesan mucho, no está auditado y la seguridad depende del nivel que te puedas permitir calcular. Cuando haya firmas post-cuánticas de verdad activas, serán mejor opción. Hasta entonces, está bien saber que tenemos algo.

## Qué he construido (las dos partes)

Con un monedero hardware no basta. También hace falta un coordinador que entienda estos scripts, y no había ninguno. Así que he hecho las dos cosas: el firmante en SeedSigner y el coordinador en Sparrow. Los dos son forks experimentales.

En SeedSigner ([código en GitHub](https://github.com/alvroble/seedsigner/tree/claude/project-thread-ljcfmf)):

- El código del candado SegWit de PQSB, sacado de su implementación en Python (una versión anterior, el "P2WSH lock with pins"), funcionando sin cambios en el dispositivo.
- Bóvedas derivadas de la semilla. La herramienta de PQSB genera secretos aleatorios y los guarda en un archivo JSON, pero la SeedSigner no guarda nada. Así que cada bóveda sale de la semilla en `m/20819'/coin'/level'/index'`, con un generador determinista en lugar de aleatoriedad. Si tienes tus palabras semilla, tienes todas tus bóvedas. La ruta es hardened, así que aunque un ordenador cuántico saque la clave normal de una bóveda a partir de la cadena, no puede volver hacia atrás hasta la semilla.
- Nada de aleatoriedad. Aparte de la semilla, nada en el dispositivo es aleatorio: las aperturas usan el nonce fijo y público de PQSB, la única firma normal usa RFC 6979 y la búsqueda cuenta en orden. Así que un mal generador de números aleatorios no puede filtrar nada, pero todo depende de la semilla. Una semilla débil deja expuestas todas las bóvedas. Además, el generador que convierte la semilla en los secretos de las bóvedas es una construcción mía, y nadie lo ha revisado.
- Pantallas nuevas. En Tools > PQSB vault eliges la semilla, el nivel (64, 72, 80 u 88) y el número de bóveda, y la exportas al coordinador con un QR animado. La firma tiene sus propias pantallas de revisión, una pantalla de progreso para la búsqueda y pantallas de error.
- Dos formas de exportar una bóveda. "Export to coordinator" es un QR animado (UR bytes) de 2.007 bytes: una cabecera "PQSBVAULT" y un byte de versión, el fingerprint de la semilla, la red, el nivel, el número de bóveda y el witness script completo de 1.985 bytes. El coordinador necesita el script para construir el gasto y para comprobar el resultado firmado. "Address QR" es un QR estático normal con solo la dirección de la bóveda. Sirve para enviar monedas a la bóveda o vigilarla desde otro monedero, pero no para gastarla.
- Comprobaciones antes de firmar. El dispositivo reconstruye el script a partir de la semilla y se niega a firmar si no coincide. También comprueba que el cambio va a otra bóveda de la misma semilla, y nunca a la bóveda que se está gastando.
- La búsqueda está en Python puro. Sin dependencias nuevas, lo que viene bien para SeedSigner, pero es lenta (más sobre esto luego).
- También hice un pequeño coordinador CLI/TUI, una red regtest en Docker y una SeedSigner simulada, para probar todo el flujo sin hardware.

En Sparrow ([código en GitHub](https://github.com/alvroble/sparrow/tree/pqsb-coordinator)):

- Un diálogo nuevo en Tools > PQSB Vaults (Experimental). Desde ahí escaneas o pegas una bóveda, actualizas su saldo, la financias desde tu monedero, creas el gasto, lo muestras como QR animado, escaneas el resultado firmado y lo emites.
- Una adaptación a Java del modelo de script de PQSB. Sparrow comprueba con él el gasto firmado, y también los límites de retransmisión, antes de dejarte emitirlo.
- Recuerda qué bóvedas están gastadas y se niega a crear un segundo gasto de la misma bóveda.
- Genera exactamente los mismos bytes de PSBT que el coordinador en Python, así que la misma SeedSigner funciona con los dos.

Las dos partes se entienden a través de un campo PSBT propietario nuevo que he definido. Va en la entrada de la bóveda y en la salida del cambio, con la clave `0xFC | "pqsb" | 0x00` y un valor de 10 bytes: el fingerprint de la semilla (4 bytes), la red (1), el nivel (1) y el índice de la bóveda (4, little-endian). Con él, la SeedSigner sabe qué bóveda tiene que reconstruir a partir de la semilla sin guardar nada. La entrada también lleva el witness UTXO y el witness script, y el dispositivo se niega a firmar si ese script no coincide con el que reconstruye. Al firmar, escribe en la transacción sin firmar el nLockTime y el nSequence que ha encontrado, y devuelve el witness final.

Lo que no he hecho:

- PQSB legacy, porque sus gastos no son estándar y los nodos no los retransmiten.
- Los solvers rápidos de PQSB. Tienen versiones en C, CUDA y Metal, pero el dispositivo usa la de Python, y por eso solo el nivel 64 es rápido.
- El formato SegWit más nuevo de PQSB. Pasaron de "pins" a "tags over groups", y yo usé el anterior.
- Más de una bóveda por transacción, y subir la comisión. Hay una sola entrada PQSB por gasto, y subir la comisión supondría un segundo gasto de la bóveda.
- Manejo estándar de PSBT. PQSB necesita campos de PSBT propios, y el firmante modifica la transacción (lo explico más adelante).

## Un gasto, paso a paso

Esto es lo que hice en testnet5, con Sparrow en testnet5 y la SeedSigner configurada en Testnet.

1. Crear dos bóvedas en la SeedSigner: Tools > PQSB vault > elegir la semilla > Level 64 (~3 s) > Vault #0 > Export to coordinator, y lo mismo para Vault #1. La segunda hace falta desde el principio, porque el cambio del gasto tiene que ir a una bóveda nueva.
2. Importar las dos en Sparrow con Tools > PQSB Vaults > Scan Vault. La exportación incluye el script completo de 1.985 bytes, así que hasta esto es un QR animado.
3. Financiar la bóveda #0. "Fund…" abre la pestaña Send normal de Sparrow con la dirección de la bóveda. Para todos los demás es solo una salida P2WSH, y nadie puede saber que es PQSB hasta que se gasta.
4. Crear el gasto. "Spend…" pide el destino, la cantidad y qué bóveda nueva recibe el cambio. Sparrow crea una PSBT con una entrada, mi pago y el cambio a la bóveda #1. Incluye los dos scripts (el de la entrada y el del cambio) y campos `pqsb` propios con el fingerprint, el nivel y el índice de la bóveda.
5. Pasársela a la SeedSigner. "Show PSBT" la muestra como un QR animado de unos 4,3 KB, y la escaneo con la SeedSigner.
6. La SeedSigner la comprueba. Ve el campo `pqsb` y entra en las pantallas de PQSB. Reconstruye el script de la bóveda #0 a partir de la semilla, comprueba que la moneda y la bóveda del cambio son suyas, y me enseña la cantidad enviada, el cambio y la comisión.
7. Revisar y firmar. Reviso las salidas y pulso "Sign (PQSB search)". La pantalla dice que espera unos 57.000 intentos, y luego una pantalla de progreso los va contando. Esta vez no tuve suerte. El número de intentos se ve en la propia transacción: el locktime está 468.811 segundos después del inicio del rango, así que el dispositivo probó unos 468.800 locktimes, unas 8 veces más que la media. La búsqueda va en orden, pero no se puede predecir dónde va a salir el acierto, así que 57.000 es solo el valor esperado. Tardó unos 30 segundos, así que mi SeedSigner hace unos 15.600 intentos por segundo.
8. Antes de mostrar nada, el dispositivo comprueba el gasto final con el modelo de Script de PQSB y con los límites de retransmisión de Bitcoin Core.
9. De vuelta a Sparrow. La SeedSigner muestra la PSBT firmada como otro QR animado y la escaneo con Sparrow. Sparrow acepta que el dispositivo haya cambiado solo el locktime y el sequence, y nada más. Luego hace su propia comprobación del script y pulso Broadcast.
10. La bóveda #0 ya está usada. Sparrow la marca como gastada, y si intento gastarla otra vez se niega.

![El diálogo PQSB Vaults de Sparrow: la bóveda 64/300 gastada, su cambio en la 64/301 y un segundo gasto rechazado](images/sparrow-pqsb-vaults.jpg)

*El diálogo PQSB Vaults en Sparrow, de mis pruebas en regtest: una bóveda gastada, su cambio en la siguiente y el segundo gasto rechazado.*

### Dentro de la transacción

La [transacción](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13) se minó en testnet5 en el bloque 9.079, el 7 de diciembre. Gasta 100.000 sats de la bóveda, envía 50.000 a una dirección normal y 48.896 de cambio a la siguiente bóveda, con una comisión de 1.104 sats (1 sat/vB). Algunos detalles que me parecieron curiosos:

- El locktime es 500.468.811. Es una marca de tiempo: domingo, 10 de noviembre de 1985. Es uno de los dos campos que el dispositivo cambia durante la búsqueda. PQSB lo mantiene entre 1985 y 2002, así que siempre está en el pasado y nunca retrasa la transacción.
- El nSequence es 0x80000001. Es el otro campo de la búsqueda, y tiene el bit 31 activado, así que no hay timelock relativo.
- Hay 51 elementos en el witness: una firma normal, luego 9 grupos de (T, clave A, apertura, clave B, índice), luego 4 tags de "pin" y, al final, el witness script de 1.985 bytes con los 79 compromisos HASH160.
- Tamaño: 4.039 bytes, 3.858 de ellos de witness. Eso son 1.104 vB (Sparrow muestra 1.103,50) y 4.414 unidades de peso. Una transacción P2WPKH normal con una entrada y dos salidas ocupa unos 141 vB, así que esta usa unas 8 veces más espacio de bloque y paga unas 8 veces más de comisión.
- La bóveda del cambio se gastó en el mismo bloque. Los 48.896 sats fueron a una dirección P2WSH nueva que parece una más, y luego gasté también esa bóveda, en la [siguiente transacción del bloque 9.079](https://testnet5.com/explorer/tx/1a842d8cc494d4a46ef2cb5056a7ae4f60ac89cc9d4d30fb3db105fe2dc8f4a0): 1.061 vB, sin cambio y otra vez con un locktime en 1985. O sea, dos gastos resistentes a la computación cuántica, uno detrás de otro, en el mismo bloque.

![El gasto de testnet5 en Sparrow: 4.039 B, 1.103,50 vB, 1.104 sats de comisión, locktime 1985-11-10](images/testnet5-spend-details.jpg)

*El gasto en Sparrow. El locktime aparece como una fecha de noviembre de 1985, porque es el campo que la SeedSigner cambió durante la búsqueda.*

![La entrada de la bóveda en Sparrow, con los elementos del witness de PQSB etiquetados como firmas y claves públicas genéricas](images/testnet5-spend-input.jpg)

*La entrada de la bóveda. Sparrow no conoce PQSB, así que muestra los elementos del witness como firmas y claves públicas normales. En realidad son las aperturas, las firmas T cortas, las claves A y B y los índices.*

## Los problemas que encontré

Funciona, pero todavía no lo usaría con dinero real. Estos son los problemas que encontré, más o menos de más a menos importante.

**1. Alguien tiene que recordar qué bóvedas están usadas, y no puede ser la SeedSigner.** Una bóveda solo se puede gastar una vez. Si firmas un segundo gasto distinto, revelas más aperturas y el candado se debilita. Firmar dos veces la misma PSBT no pasa nada, porque el dispositivo es determinista y da exactamente la misma transacción. SeedSigner no guarda estado por diseño, así que no sabe si ya firmó algo para la bóveda #0. Eso solo lo sabe el coordinador. Si usas dos coordinadores, restauras tu semilla en otro monedero o pierdes el archivo del monedero de Sparrow, tienes que reconstruir ese estado revisando la cadena bóveda por bóveda. Y si alguien envía monedas dos veces a una bóveda, la segunda no se puede gastar de forma segura. Cada gasto vacía la bóveda (el cambio va a la siguiente), pero llevar la cuenta entre dispositivos es cosa tuya. Al menos bóvedas no faltan: unos 2.100 millones por nivel y por semilla.

**2. Los códigos QR son enormes.** La PSBT que va a la SeedSigner ocupa unos 4,3 KB, porque el script de 1.985 bytes va dos veces, una para la entrada y otra para la bóveda del cambio (sin cambio son unos 2,2 KB). La PSBT firmada que vuelve tiene un tamaño parecido. Por defecto, los QR animados de SeedSigner llevan 30 bytes por fotograma, a unos 6 fotogramas por segundo como mucho. En teoría eso son entre 15 y 30 s para pasar la PSBT al dispositivo y entre 30 y 45 s para traer la firmada de vuelta (unos 10 s con densidad alta). En la práctica fue peor: unos 45 segundos para escanear la PSBT con la SeedSigner, y más o menos un minuto y medio sujetando la SeedSigner delante de la cámara del portátil para meter el gasto firmado en Sparrow.

**3. Por encima del nivel 64 el dispositivo es demasiado lento.** Cada 8 bits extra de seguridad multiplican el trabajo por 256. La transacción ocupa lo mismo en todos los niveles, solo se alarga la búsqueda.

| Nivel | Intentos esperados | Tiempo en mi SeedSigner |
| --- | --- | --- |
| 64 | ~57.000 | ~4 s |
| 72 | ~15 millones | ~16 min |
| 80 | ~3.700 millones | ~2,7 días |
| 88 | ~950.000 millones | ~2 años |

Estos tiempos usan la velocidad que medí en mi SeedSigner, unos 15.600 intentos por segundo en Python. Son medias, y como se vio en mi gasto, una búsqueda puede tardar varias veces más. El problema es que los autores de PQSB recomiendan 80 bits o más para cantidades de verdad, y en una SeedSigner eso son casi tres días de cálculo. Para arreglarlo hace falta una búsqueda nativa en el dispositivo o un hardware más rápido. Podrías mandar la búsqueda a una GPU, que es rápida, pero entonces ese ordenador ve todos tus secretos.

**4. Usa unas 8 veces más espacio de bloque.** Unos 1.100 vB por gasto, frente a unos 141 de uno normal. Y no puedes usar RBF para subir la comisión, porque la transacción de reemplazo sería un segundo gasto de la bóveda.

**5. No sigue los estándares de los monederos.** Necesita campos de PSBT propios. Además, el firmante cambia el locktime y el sequence de la transacción sin firmar, y el BIP 174 no lo permite, así que cada coordinador necesita código especial para esto. Hoy solo lo entienden dos coordinadores: mi fork de Sparrow y mi herramienta en Python.

### Qué haría distinto en la UX

Esto era un experimento, y algunas de mis decisiones complicaron las cosas más de la cuenta:

- No meter los scripts en la PSBT. El dispositivo puede reconstruirlos a partir de la semilla con el nivel y el índice, así que la PSBT de ida podría ocupar menos de 1 KB en lugar de 4,3 KB.
- Devolver solo lo nuevo (los elementos del witness, el locktime y el sequence), no la PSBT firmada entera. El coordinador ya tiene todo lo demás, incluido el script de 1.985 bytes.
- Exportar las bóvedas solo como direcciones. El coordinador necesita la dirección para financiar y vigilar una bóveda, no el script completo, así que cabrían muchas bóvedas en un solo QR en lugar de un QR animado por bóveda.
- Elegir la bóveda del cambio automáticamente (el siguiente índice sin usar) en lugar de preguntarla.
- Vigilar un rango de direcciones de bóvedas, como el gap limit de los monederos normales, para que un coordinador pueda encontrar las bóvedas usadas en la cadena después de una restauración.
- Usar por defecto una densidad de QR más alta para las transferencias PQSB.
- Ofrecer solo el nivel 64 en el dispositivo, o mostrar un aviso claro para el 72 y superiores, ya que hoy no son utilizables.

## ¿Es práctico?

Todavía no, pero está más cerca de lo que pensaba. Un firmante air-gapped, sin estado y de código abierto puede hacer hoy gastos resistentes a la computación cuántica en Bitcoin, y un coordinador normal como Sparrow puede trabajar con él. Lo que falta no es criptografía ni un cambio de consenso. Hace falta una búsqueda nativa y rápida en el dispositivo, una forma estándar de llevar la cuenta de las bóvedas entre monederos y reglas de PSBT para que los monederos no necesiten código especial.

Me gusta que sean problemas de monederos y no de consenso. Si los ordenadores cuánticos llegan a ser una amenaza real, arreglar los monederos es mucho más rápido que ponerse de acuerdo en un soft fork.

Si quieres verlo con más detalle:

- Repositorio y paper de PQSB: [github.com/EspressoSystems/PQSB](https://github.com/EspressoSystems/PQSB)
- Mi fork de SeedSigner: [github.com/alvroble/seedsigner](https://github.com/alvroble/seedsigner/tree/claude/project-thread-ljcfmf)
- Mi fork de Sparrow: [github.com/alvroble/sparrow](https://github.com/alvroble/sparrow/tree/pqsb-coordinator)
- El gasto en testnet5: [ed3e0e0f…6b13](https://testnet5.com/explorer/tx/ed3e0e0fe1e7ae9320443de0e95c745add03a7cdebf3a6e71f0f0197bb3b6b13)

Recuerda que esto es código de investigación sin auditar. Úsalo solo en redes de prueba.

Dicho esto, puede que lo pruebe yo mismo con una pequeña cantidad de dinero real en mainnet en las próximas semanas :)
