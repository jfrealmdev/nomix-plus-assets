# NOMIX · assets públicos

Este repositorio existe para una sola cosa: **alojar el modelo del asistente
local de NOMIX** para que la app pueda descargarlo.

No contiene código de NOMIX. El código vive en un repositorio privado aparte.

## Por qué es público

Los adjuntos de un release de un repositorio privado solo se pueden descargar
con un token de autenticación. Meter un token dentro del APK no serviría:
cualquiera puede extraerlo descomprimiendo el archivo, y equivaldría a regalar
acceso al repositorio privado.

Separar el modelo en un repositorio público resuelve eso sin exponer el código.

## Qué hay aquí

El modelo se distribuye como **adjunto de un release**, no como archivo del
repositorio: pesa 290 MB y GitHub rechaza archivos de más de 100 MB en git.

| Release | Archivo | Tamaño | SHA-256 |
|---|---|---|---|
| `modelo-v1` | `gemma3-270m-it-q8.task` | 290 MB | `0f7147f1c22eaf758b819bbf7841793e4c90096c9352cde7fbe5c631f2265ef5` |

El APK verifica esa huella antes de instalar el archivo. Si no coincide, la
descarga se rechaza.

## Sobre el modelo

`gemma3-270m-it-q8.task` es una variante de **Gemma 3 270M** convertida al
formato `.task` de MediaPipe, tomada de
[`litert-community/gemma-3-270m-it`](https://huggingface.co/litert-community/gemma-3-270m-it).

Se eligió el de 270M y no el de 1B porque el `.task` más pequeño de Gemma 3 1B
pesa 1.02 GB, inviable para el parque de teléfonos al que apunta NOMIX. La tarea
que hace el modelo —extraer campos de una alerta bancaria corta— no necesita un
modelo conversacional.

## Licencia del modelo

Gemma se distribuye bajo los [Gemma Terms of
Use](https://ai.google.dev/gemma/terms) de Google, con su [Política de Uso
Prohibido](https://ai.google.dev/gemma/prohibited_use_policy). Esos términos
acompañan al modelo y se aplican a quien lo use o lo redistribuya desde aquí.

El modelo es de Google; este repositorio solo lo aloja para que la app pueda
descargarlo.

## Cómo se actualiza

Desde el repositorio de NOMIX:

```bash
npm run modelo:hash <ruta-al-.task> <url-del-release>
```

Imprime el SHA-256 y las líneas exactas para `android/app/build.gradle`. Después
se sube el archivo como adjunto de un release nuevo y se recompila el APK.
