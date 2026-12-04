# TamaFi

- Chip: ESP32-S3.
- Flash: 16 MB.
- USB-serial: CP2102.
- Escritura: `0x0`; `eraseAll: true` (borra toda la memoria y los ajustes).

| Versión | Archivo | Tamaño | SHA-256 |
| --- | --- | --- | --- |
| MK_GH0ST3CH netcat 0 · V1.01 | `MK_GH0ST3CH_netcat_0_V1.01_TamaFi_V2.bin` | 1709600 bytes | `1216cffde4799c4d7861d4bcb1cdf16b783ba163a369bde88f2719c892aa6a52` |
| MK_GH0ST3CH netcat 0 · V1.00 | `MK_GH0ST3CH_netcat_0_V1.00_TamaFi_V2.bin` | 16777216 bytes | `4796cd3bdb3410f112628a7389c17910bae96a26133fab35420f96a802cce529` |

- Ambas son imágenes completas de fábrica para escribir en `0x0`.
- V1.01 usa un diseño de particiones con `factory` + `spiffs`; V1.00 conserva el diseño anterior con `app0`/`app1` y OTA.
- El modelo 3D es una interpretación visual de la foto proporcionada por el propietario; no identifica la revisión de hardware.
