# ESP32-DIV V2.1

Imágenes completas basadas en ESP32-DIV 1.7.2 stable. Se escriben en `0x0` con borrado completo previo; se pierden los ajustes guardados.

| Versión | Archivo | Tamaño | SHA-256 |
| --- | --- | --- | --- |
| MK SIGNAL v1.90 · DIV V2.1 | `ESP32-DIV-1.7.2-stable-by_MK_SIGNAL_v1.90-DIV-V2.1-full.bin` | 2620128 bytes | `146044dd91425a28c0361142f7b01c8be90de7ef402ff7fc9ebc207f27cfcefe` |
| MK SIGNAL v1.81 · DIV V2.1 | `ESP32-DIV-1.7.2-stable-by_MK_SIGNAL_v1.81-DIV-V2.1-full.bin` | 2585664 bytes | `64c1989fccdb0a0256512e83e0430d82954e71b5562147e8d1727d3d946778d4` |

- Ambas son imágenes ESP32-S3 con cabecera de flash de 16 MB.
- La cabecera del cargador en `0x0` y la aplicación en `0x10000` son válidas; la tabla de particiones está en `0x8000`.
- No intercambiar con las imágenes de ESP32-DIV 2.0.
