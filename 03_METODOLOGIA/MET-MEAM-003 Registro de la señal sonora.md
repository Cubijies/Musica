---
tipo: metodologia
id: MET-MEAM-003
aliases:
  - MET-MEAM-003
titulo: "Registro de la señal sonora en estudios MEAM (propuesta de ingeniería)"
estado_trabajo: en_revision
proyecto: ARQUITECTURA_MEMORIA_MUSICAL
version: 0.1
dimensiones:
  - "[[DM_01_Fenomeno_Musical]]"
fecha_creacion: 2026-12-19
fecha_revision: 2026-12-19
tags:
  - metodologia
  - ingenieria-de-sonido
---

# MET-MEAM-003. Registro de la señal sonora

> **Estatus: inferencia de ingeniería de sonido del proyecto, no evidencia.** Se propone porque el corpus no contiene ningún estudio que manipule versión, masterización, dispositivo o nivel con la misma canción y la misma persona (laguna de H5a; véase [[SIN-006 Matriz de hipótesis]]). Los estudios leídos describen el estímulo de forma desigual: Nawaz y Omigie (2025) usan descriptores acústicos de Spotify, una «caja negra» no auditada; Baird y Samson, El Haj y Janata usan extractos de duración variable.

## Campos mínimos que registrar por estímulo
| Campo | Qué anotar | Por qué importa |
|---|---|---|
| Identidad | Intérprete, álbum, año de la grabación original | La persona puede ligar el recuerdo a **una** versión |
| Versión | Original, remasterización (año), regrabación, versión en directo, edición radio | Una remasterización cambia dinámica y timbre |
| Fuente y códec | Formato de archivo, códec, tasa de bits, frecuencia de muestreo | La compresión con pérdida altera la señal |
| Segmento | Tiempos de inicio y fin, fundidos, duración | El comienzo de la canción no es equivalente al estribillo |
| Nivel | Sonoridad integrada en LUFS (ITU-R BS.1770 / EBU R128) y pico real (dBTP) | Igualar nivel evita confundir *volumen* con *familiaridad o agrado* |
| Reproducción | Auriculares o altavoces, modelo, calibración (nivel en dB SPL medido) | El dispositivo cambia respuesta en frecuencia y nivel |
| Espacio | Cabina, sala o en línea sin control; ruido de fondo | En estudios en línea el control es nulo |
| Oyente | Audiometría o autoinforme auditivo, edad | La pérdida auditiva afecta lo que se oye |

## Reglas operativas
1. Registrar los campos aunque no se manipulen: así una discrepancia futura puede explicarse.
2. Si el estudio compara versiones, mantener igual la sonoridad (LUFS) entre ellas.
3. Una variable no registrada se escribe «no medida», no se supone igual.
4. Estas reglas no modifican el Protocolo [[PROTOCOLO_ANALISIS_MULTIDIMENSIONAL_MEAM]]; son un complemento para la Dimensión 1.

## Experimento que cerraría H5a (propuesta)
Misma canción y mismos participantes con versión original y remasterizada, igualadas en LUFS, con dos tipos de dispositivo; medir probabilidad y latencia de recuperación, por separado de intensidad y valencia.
