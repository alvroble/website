+++
title = "pydnssec-prover: una auditoría de seguridad antes de publicarlo"
date = "2026-12-12"
draft = false
description = "Una auditoría hecha con IA de pydnssec-prover, un port en Python puro del dnssec-prover de Rust que comprueba pruebas DNSSEC como las instrucciones de pago de BIP 353. 13 bugs corregidos, y tras las correcciones el port da el mismo veredicto que la referencia en Rust con todas las entradas probadas."
categories = ["AI Reports", "Bitcoin"]
tags = ["bitcoin", "bip353", "dnssec", "rfc9102", "python", "security", "audit", "differential-testing"]

[[metrics]]
  label = "Bugs encontrados y corregidos antes de publicar, 3 de ellos críticos o altos"
  value = "13"
[[metrics]]
  label = "Entradas en las que el port y la referencia en Rust no coinciden, tras las correcciones"
  value = "0"
[[metrics]]
  label = "Entradas comparadas con la referencia en Rust"
  value = "21.836"
[[metrics]]
  label = "Dependencias en tiempo de ejecución"
  value = "0"

[ai]
  models = ["Claude Opus 5.5"]
  tools = ["Claude Code", "un oráculo en Rust compilado a partir de dnssec-prover 0.6.11", "vectores de Project Wycheproof"]
  role = "Revisó los pull requests, comparó el código con la referencia en Rust línea a línea, construyó las pruebas diferenciales, escribió las correcciones y este informe."
  human = "Fijé el alcance y los principios de desarrollo, revisé y firmé cada commit e hice el merge de cada pull request."
+++

> **Una auditoría hecha con IA, no una profesional.** Encuentra bugs comparando el port con la referencia en Rust y con vectores de prueba publicados. No puede demostrar que no haya bugs, y la referencia en Rust queda fuera de su alcance.

[pydnssec-prover](https://github.com/alvroble/pydnssec-prover) comprueba pruebas DNSSEC [RFC 9102](https://www.rfc-editor.org/rfc/rfc9102) en Python puro, sin dependencias. Una cartera puede usarlo para comprobar sin conexión instrucciones de pago [BIP 353](https://github.com/bitcoin/bips/blob/master/bip-0353.mediawiki) como `matt@mattcorallo.com`: la prueba encadena la respuesta DNS hasta la clave raíz, así que la cartera no tiene que fiarse de ningún resolver. Es un port del [dnssec-prover](https://github.com/TheBlueMatt/dnssec-prover) en Rust de Matt Corallo.

Este informe cubre el código en el [commit 3f8c1fd](https://github.com/alvroble/pydnssec-prover/commit/3f8c1fd), después de cuatro pull requests con correcciones y antes de la primera versión.

## Veredicto

No se encontró ninguna forma de hacer que la librería acepte una prueba falsificada, ni una prueba de un nombre como respuesta para otro. Eso solo es cierto después de las correcciones de abajo; antes había tres formas. Con todas las entradas probadas, el port y la referencia en Rust dan ahora el mismo veredicto.

La librería es segura de usar si quien la llama hace las tres cosas de [Qué debe hacer quien la use](#qué-debe-hacer-quien-la-use).

## Cómo se comprobó

El port tiene que aceptar exactamente lo que acepta la referencia en Rust. Ni más, o un atacante tiene por dónde entrar; ni menos, o fallan pagos válidos. Así que cada prueba les da a los dos la misma prueba y el mismo nombre y compara los resultados: el veredicto, los registros verificados y la ventana de validez.

```text
                 ┌─▶ dnssec-prover 0.6.11 (Rust) ───────┐
  (proof, name) ─┤                                      ├─▶ result == result ?
                 └─▶ pydnssec-prover (Python) ──────────┘
```

Además, cada módulo se comparó línea a línea con su equivalente en Rust: el parser, el recorrido de la delegación, las pruebas de no existencia NSEC y NSEC3, el manejo de CNAME y DNAME, RSA y ECDSA.

{{< bars title="Entradas comparadas con la referencia en Rust: diferencias tras las correcciones = 0" >}}
Pruebas reales y fabricadas (corpus) | 38 | 38
Vectores de firma de Wycheproof | 2280 | 2.280
Casos límite y bits cambiados en firmas | 5668 | 5.668
Pruebas con bits cambiados | 6250 | 6.250
Pruebas con registros quitados, repetidos, reordenados o añadidos | 7600 | 7.600
{{< /bars >}}

## Qué se encontró

13 bugs, todos corregidos y mergeados. Cada corrección vino con un test que falla sin ella.

| Gravedad | Bug | Qué podía hacer un atacante o una red mala | Corregido en |
|---|---|---|---|
| **Crítica** | `verify_byte_stream` ignoraba el nombre por el que se le preguntaba | Pasar una prueba válida de `alice@example.com` como respuesta para `bob@example.com` y que se aceptara la dirección de pago de Alice para Bob | [#5](https://github.com/alvroble/pydnssec-prover/pull/5) |
| **Alta** | Se aceptaba una prueba sin el registro NSEC3 que demuestra que "no existe un nombre más cercano" | Quitar ese registro y hacer que una respuesta comodín sustituya a un nombre que tiene sus propios registros ([#1](https://github.com/alvroble/pydnssec-prover/issues/1)) | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| **Alta** | Un DNAME de `foo.com.` se aplicaba a `evilfoo.com.` | Quien controla `foo.com.` redirige las búsquedas bajo `evilfoo.com.` | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| Media | Un ciclo de CNAME hacía que la resolución de nombres no terminara nunca | Colgar a quien llama con una prueba que contiene un bucle de CNAME | [#3](https://github.com/alvroble/pydnssec-prover/pull/3) |
| Media | Las firmas de una clave aún no publicada hacían fallar toda la prueba | Nada malicioso: se rechazaban pruebas válidas de zonas en mitad de un cambio de clave, como en Rust 0.6.10 | [#8](https://github.com/alvroble/pydnssec-prover/pull/8) |
| Media | La comprobación del relleno RSA se saltaba con claves de 680 bits o menos | Aceptar una firma sin la cabecera PKCS#1 de una clave así. Claves tan pequeñas se pueden factorizar de todas formas | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Baja | Cuatro casos en que RSA y ECDSA aceptaban entradas que Rust rechaza: módulos pares, firmas rellenadas por encima de 512 bytes, hashes demasiado largos y algunas firmas ECDSA válidas pero raras que Rust rechaza a propósito | Hacer que las dos implementaciones no coincidan con una prueba. Ninguno es una falsificación | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Baja | Un inverso modular recursivo convertía pruebas válidas en "invalid" al llamarlo desde una pila de llamadas profunda | Nada malicioso: un pago correcto fallaría | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Baja | Todos los módulos recurrían a importar módulos de primer nivel llamados `rsa`, `crypto`, `ec`… | Si alguna vez fallaba un import relativo, cargar cualquier módulo instalado con ese nombre | [#9](https://github.com/alvroble/pydnssec-prover/pull/9) |
| Baja | Los errores devolvían texto de excepciones construido a partir de la entrada | Meter texto controlado por la entrada en los logs o la interfaz de quien llama | [#5](https://github.com/alvroble/pydnssec-prover/pull/5) |

La corrección del cambio de clave sigue a [dnssec-prover 0.6.11](https://github.com/TheBlueMatt/dnssec-prover/releases/tag/v0.6.11), publicado cinco días antes. El port sigue ahora esa versión.

## Qué se sostiene

{{< stats >}}
Vectores de Wycheproof marcados como inválidos que se aceptan | 0
Anclas de confianza raíz, idénticas a las de IANA | 2 / 2
Comprobaciones de firma por prueba, como máximo | 20
Segundos para rechazar 10 MB de entrada hostil | < 1
{{< /stats >}}

- **La raíz de confianza es correcta.** Las dos claves raíz son KSK-2017 (tag 20326) y KSK-2024 (tag 38696) de IANA, con digest SHA-256, las mismas que en el código en Rust.
- **Sin degradación.** Un registro DS SHA-1 solo se usa cuando la zona no publica ninguno SHA-256 o SHA-384, como en Rust.
- **El coste está acotado.** Como máximo 20 comprobaciones de firma por prueba (protección contra KeyTrap), NSEC3 limitado a 2.500 iteraciones, nombres limitados a 255 bytes y a 255 saltos de compresión. El tiempo crece linealmente con la entrada: menos de 0,1 s por MB de registros hostiles.
- **No hace falta tiempo constante.** Todas las entradas de las comprobaciones de firma son públicas.
- **Cadena de suministro.** Sin dependencias en tiempo de ejecución. La CI fija cada GitHub Action por commit, compila el oráculo en Rust con `--locked` y un toolchain fijado, y se ejecuta con permisos de solo lectura.

## Qué debe hacer quien la use

1. **Comprobar la hora.** La librería no lee el reloj, igual que la de Rust. Antes de usar ningún registro, hay que comprobar que `valid_from ≤ ahora ≤ expires`. Si no, se aceptará una prueba antigua y caducada.
2. **Limitar el tamaño de la entrada.** El coste es lineal, pero no tiene límite. Una prueba BIP 353 ocupa unos pocos KB, así que rechazar todo lo que pase de, por ejemplo, 64 KB es seguro.
3. **Aplicar las reglas propias de BIP 353.** La librería comprueba DNSSEC, no BIP 353. Por ejemplo, dos registros TXT `bitcoin:` son una respuesta DNSSEC válida, y rechazarlos le toca a la cartera.

## Límites de esta auditoría

- **Se confía en la referencia.** Coincidir con Rust significa compartir sus bugs, si los tiene.
- **Ed25519 (algoritmo 15) no está soportado** en ninguna de las dos implementaciones: esas zonas dan `unsupported_algorithm`.
- **Las entradas aleatorias y mutadas encuentran casos límite, no todo.** Las pruebas diferenciales cubren lo que alcanza el corpus: zonas RSA y ECDSA, NSEC y NSEC3, comodines, CNAME y DNAME.
- **Pendiente antes de la 1.0:** quitar el aviso de "trabajo en curso", elegir la versión y publicar en PyPI con trusted publishing.

## Cómo reproducirlo

```sh
git clone https://github.com/alvroble/pydnssec-prover && cd pydnssec-prover
pip install -e ".[test]"
pytest tests/
pytest difftest/
python3 difftest/run.py
```

`pytest tests/` ejecuta los tests unitarios, incluido Wycheproof. `pytest difftest/` compila el oráculo en Rust, que necesita `cargo`, y compara. `difftest/run.py` imprime una línea por prueba: 38 MATCH, 0 DIVERGE.

**Fuentes:** [pydnssec-prover](https://github.com/alvroble/pydnssec-prover) · [dnssec-prover](https://github.com/TheBlueMatt/dnssec-prover) · [RFC 9102](https://www.rfc-editor.org/rfc/rfc9102) · [BIP 353](https://github.com/bitcoin/bips/blob/master/bip-0353.mediawiki) · [Anclas raíz de IANA](https://data.iana.org/root-anchors/root-anchors.xml) · [Project Wycheproof](https://github.com/C2SP/wycheproof)
