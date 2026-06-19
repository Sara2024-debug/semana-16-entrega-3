# README de entrega final

## 1. Nombre del proyecto

Feria Rural Digital PRO - Entrega incremental final Semana 16

## 2. Descripción general

Este proyecto es una aplicación web final para registrar visitantes de una feria rural digital, consultar la información guardada en JSON Server, visualizar métricas en un dashboard, registrar decisiones técnicas, completar checklist final, proponer mejoras continuas y generar un informe final en PDF.

La entrega está preparada para exposición técnica, por eso incluye documentación completa, plan de mejora, preguntas de defensa, informe del incremento aplicado y carpetas de evidencias organizadas.

## 3. Objetivo del proyecto

El objetivo es entregar una versión final funcional, documentada y preparada para exposición, demostrando que el proyecto puede ejecutarse, validarse, corregirse, explicarse técnicamente y mejorarse en futuras versiones.

## 4. Tecnologías utilizadas

| Tecnología | Para qué se usó en el proyecto |
|---|---|
| HTML | Para crear la estructura general del sitio. |
| CSS | Para el diseño visual, responsive y estilos personalizados. |
| JavaScript | Para la lógica del proyecto, validaciones, API y eventos. |
| Vite | Para ejecutar el proyecto en desarrollo. |
| JSON Server | Para simular una base de datos local con `db.json`. |
| Bootstrap | Para crear una interfaz organizada y responsive. |
| SweetAlert2 | Para alertas de éxito, error y confirmación. |
| Chart.js | Para mostrar métricas visuales en el dashboard. |
| jsPDF/html2canvas | Para generar el informe final en formato PDF. |

## 5. Instalación

```bash
npm install
```

## 6. Ejecución

```bash
npm run start
```

Rutas para revisar:

```text
http://localhost:5173
http://localhost:3001/visitantes
http://localhost:3001/mejoras
http://localhost:3001/checklist
http://localhost:3001/decisiones
```

## 7. Funcionalidades principales

1. Registro de visitantes.
2. Validación de datos antes de guardar.
3. Consulta de visitantes desde JSON Server.
4. Dashboard con métricas y gráfico.
5. Registro de mejoras continuas.
6. Checklist interactivo de entrega final.
7. Registro de decisiones técnicas.
8. Generación de informe final en PDF.
9. Preparación de exposición técnica.
10. Preguntas de defensa del proyecto.

## 8. Pruebas realizadas

| Prueba | Resultado | Evidencia |
|---|---|---|
| `npm install` | Se instalan las dependencias. | `evidencias/pruebas/npm-install.png` |
| `npm run start` | Ejecuta Vite y JSON Server. | `evidencias/pruebas/npm-start.png` |
| Sitio en navegador | Carga correctamente en `localhost:5173`. | `evidencias/proyecto-funcionando/sitio.png` |
| JSON Server | La API responde en puerto 3001. | `evidencias/json-server/api.png` |
| Formulario vacío | Muestra errores. | `evidencias/pruebas/formulario-vacio.png` |
| Teléfono inválido | Rechaza números diferentes de 10 dígitos. | `evidencias/pruebas/telefono-invalido.png` |
| Registro correcto | Guarda visitante en `db.json`. | `evidencias/json-server/visitantes.png` |
| Dashboard | Actualiza métricas y gráfico. | `evidencias/pruebas/dashboard.png` |
| Informe PDF | Permite generar PDF final. | `evidencias/informe-final/pdf-generado.png` |

## 9. Errores corregidos

| Error encontrado | Archivo modificado | Corrección aplicada |
|---|---|---|
| Faltaban dependencias para generar PDF. | `package.json` | Se agregaron `jspdf` y `html2canvas`. |
| El teléfono podía aceptar longitudes no exactas. | `src/js/validaciones.js` | Se ajustó a exactamente 10 dígitos. |
| `crypto.randomUUID` podía fallar en algunos entornos. | `src/js/validaciones.js` | Se agregó fallback seguro. |
| Documentación final incompleta. | `docs/` y `README_ENTREGA.md` | Se completaron todos los documentos. |

## 10. Decisiones técnicas importantes

1. Usar JSON Server para simular una API local y evidenciar datos guardados.
2. Usar jsPDF y html2canvas para generar un informe final descargable.
3. Separar el código en módulos para facilitar mantenimiento y exposición.

## 11. Mejora continua

1. Migrar a una base de datos real como Firebase o Supabase.
2. Agregar autenticación y roles de usuario.
3. Exportar reportes con filtros avanzados.

## 12. Conclusiones de aprendizaje

Aprendí que una entrega final debe demostrar funcionamiento, documentación, validación, evidencias y argumentación técnica. También entendí que un proyecto puede funcionar y aun así tener mejoras futuras para hacerlo más seguro, útil y profesional.
