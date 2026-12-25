---
tipo: decision
id: DEC-001
aliases:
  - DEC-001
titulo: "Diccionario v1.1, año de edición y tratamiento de citas no verificadas"
decision: "Adoptar Diccionario v1.1, año de edición impresa y marca de nivel de lectura"
motivo: "Las notas existentes usaban clases y estados que el Diccionario v1.0 no contemplaba; las citas mezclaban año en línea e impreso"
afecta_a:
  - "[[03 - Diccionario Maestro de Propiedades]]"
fecha_decision: 2026-12-18
estado_trabajo: vigente
proyecto: ARQUITECTURA_MEMORIA_MUSICAL
fecha_creacion: 2026-12-18
tags:
  - decision
---

# DEC-001. Diccionario v1.1 y convenciones

Decisión adoptada el 2026-12-18 por el director operativo con la aprobación del investigador principal.

## Decisiones
1. **Diccionario v1.1** en lugar de reescribir las notas. El Diccionario v1.0 no contemplaba clases (`analisis_critico`, auditorías, `metodologia`, `fundamento_conceptual`, `documento_maestro`) ni estados (`analizado`, `revisado`, `provisional`, `en_desarrollo`, `desarrollado`, `verificado_con_limites`, `documento_base`) que el trabajo ya usaba. Forzar los contenidos a un vocabulario incompleto habría empobrecido el registro. La v1.0 se conserva como [[03a - Diccionario Maestro de Propiedades v1.0 (archivado)]].
2. **Año de cita = año de edición impresa.** El año en línea se guarda en `anio_en_linea` cuando difiere. Aplica a artículos y libros (año de la primera edición verificada, con las demás ediciones listadas).
3. **Nivel de lectura obligatorio** en toda publicación: `texto_completo`, `parcial`, `resumen`, `no_leido`. Ninguna conclusión puede superar el nivel de lectura de su fuente.
4. **Citas no verificadas** ("Hennessy 2025", "Vuong 2026") permanecen como texto con marca "pendiente de verificar"; no se enlazan ni se tratan como estudios por comparar.
5. **Sin modificaciones masivas sin copia.** Todos los cambios se hicieron sobre una copia del vault; el original permanece intacto. Cada cambio consta en [[BIT-001 Bitácora de cambios 2026-12-18]].

## Propiedades afectadas
`tipo`, `estado_trabajo`, `anio`, `anio_en_linea`, `aliases`, `tipo_evidencia`, `nivel_lectura`, `pmcid` (sección 4.7 del Diccionario).

## Compatibilidad con notas existentes
Se corrigieron 7 notas con `tipo: dimension` que eran análisis críticos o auditorías, 1 propiedad `año`, 2 `anio` ausentes y 8 notas con espacio previo al YAML. Los demás valores heredados quedan aceptados por la v1.1.
