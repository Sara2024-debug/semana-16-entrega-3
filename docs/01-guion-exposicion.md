# 01 - Guion de exposición final

## 1. Saludo e introducción

Buenos días. Mi nombre es Sara Nikol Salgado Villada y hoy voy a presentar mi proyecto final llamado Feria Rural Digital PRO. En esta exposición voy a mostrar su funcionamiento, explicar las tecnologías utilizadas, justificar decisiones técnicas y presentar el plan de mejora continua.

## 2. Nombre del proyecto

Feria Rural Digital PRO - Entrega incremental final Semana 16.

## 3. Problema o necesidad que resuelve

El proyecto busca organizar el registro de visitantes de una feria rural digital. Ayuda a evitar registros manuales desordenados y permite consultar información, revisar métricas y preparar evidencias de forma más clara.

## 4. Público objetivo

Está pensado para organizadores de ferias, instituciones educativas, comunidades rurales o personas que necesiten registrar participantes y presentar resultados de forma organizada.

## 5. Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|---|---|
| HTML | Estructura del sitio. |
| CSS | Diseño visual y responsive. |
| JavaScript | Lógica, validaciones y conexión con la API. |
| Vite | Servidor local de desarrollo. |
| JSON Server | API local y almacenamiento en `db.json`. |
| Bootstrap | Diseño responsive y componentes visuales. |
| SweetAlert2 | Alertas y confirmaciones. |
| Chart.js | Gráficos del dashboard. |
| jsPDF/html2canvas | Generación del informe final en PDF. |

## 6. Demostración funcional

Durante la demo mostraré:

- [x] Inicio del sitio.
- [x] Formulario de visitantes.
- [x] Tabla de registros.
- [x] JSON Server.
- [x] Dashboard.
- [x] Checklist final.
- [x] Decisiones técnicas.
- [x] Mejora continua.
- [x] Informe final PDF.

## 7. Pruebas realizadas

Realicé pruebas de instalación, ejecución, JSON Server, formulario vacío, correo inválido, teléfono inválido, registro correcto, dashboard, checklist, mejora continua, generación de PDF, consola limpia y vista responsive.

## 8. Errores o retos corregidos

Corregí la validación del teléfono para exigir exactamente 10 dígitos, agregué dependencias necesarias para generar el PDF y dejé fallback para el ID en caso de que `crypto.randomUUID` no funcione.

## 9. Decisiones técnicas que voy a defender

1. Usar JSON Server para simular una API local.
2. Usar módulos JavaScript para mantener el código organizado.
3. Usar jsPDF/html2canvas para generar un informe final descargable.

## 10. Plan de mejora continua

En una siguiente versión agregaría autenticación, exportación avanzada de reportes y migración a una base de datos real.

## 11. Cierre

Este proyecto me permitió entender que una entrega final no es solo código funcionando. También debe estar documentada, probada, sustentada con evidencias y lista para ser explicada técnicamente.
