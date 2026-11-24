# ESP32-DIV V2

Imágenes completas basadas en ESP32-DIV 1.7.2 stable. Se escriben en `0x0` con borrado completo previo; se pierden los ajustes guardados.

| Versión | Archivo | Tamaño | SHA-256 |
| --- | --- | --- | --- |
| MK SIGNAL v1.90 · DIV V2 | `ESP32-DIV-1.7.2-stable-by_MK_SIGNAL_v1.90-DIV-V2-full.bin` | 2619952 bytes | `85a3dfe4f05c0de2ffc1c914ef0ca0b91602642c7a09c33fc78431a13f5eaf51` |
| MK SIGNAL · DIV V2 (versión anterior) | `ESP32-DIV-1.7.2-stable-by_MK_SIGNAL-DIV-V2-full.bin` | 2385680 bytes | `1a30ef2acc6dbf9a2ea4e98dac821e0343b5939406ae6ca3470146f17574d36d` |

- Ambas son imágenes ESP32-S3 con cabecera de flash de 16 MB.
- La cabecera del cargador en `0x0` y la aplicación en `0x10000` son válidas; la tabla de particiones está en `0x8000`.
- No intercambiar con las imágenes de ESP32-DIV V2.1.
