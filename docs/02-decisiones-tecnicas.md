# 02 - Decisiones técnicas

## Tabla de decisiones

| Decisión técnica | Por qué la tomé | Beneficio para el proyecto | Evidencia |
|---|---|---|---|
| Usar Bootstrap | Para crear una interfaz responsive más rápido. | Mejora presentación y adaptación móvil. | `index.html` |
| Usar JSON Server | Para simular una API local. | Permite guardar y consultar datos. | `db.json`, `src/js/api.js` |
| Separar archivos JS por módulos | Para organizar mejor el código. | Facilita mantenimiento y exposición. | `src/js/` |
| Crear validaciones antes de guardar datos | Para evitar información incorrecta. | Mejora calidad de registros. | `src/js/validaciones.js` |
| Usar SweetAlert2 | Para mostrar alertas más claras. | Mejora experiencia del usuario. | `src/js/app.js` |
| Usar Chart.js | Para visualizar métricas. | Apoya la exposición con datos gráficos. | `src/js/dashboard.js` |
| Generar informe PDF | Para entregar resumen descargable. | Hace más profesional la entrega. | `src/js/informePdf.js` |
| Documentar con README | Para explicar instalación, ejecución y pruebas. | Facilita revisión del docente. | `README_ENTREGA.md` |

## Decisión más importante

La decisión más importante fue usar JSON Server, porque permitió demostrar que el proyecto no solo muestra información en pantalla, sino que también guarda y consulta datos desde una API local.

## Decisión que cambiaría

Si volviera a desarrollar el proyecto, cambiaría JSON Server por una base de datos real como Firebase o Supabase, porque eso permitiría usar el proyecto en un entorno más real y con mayor seguridad.
