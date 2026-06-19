# 07 - Preguntas de defensa del proyecto

## Respuestas preparadas

1. ¿Qué problema resuelve tu proyecto?

Resuelve la necesidad de registrar y organizar visitantes de una feria rural digital de forma más clara y ordenada.

2. ¿Para qué tipo de usuario fue pensado?

Fue pensado para organizadores de ferias, instituciones o personas que necesiten llevar control de participantes.

3. ¿Qué tecnologías utilizaste y por qué?

Utilicé HTML, CSS, JavaScript, Vite, JSON Server, Bootstrap, SweetAlert2, Chart.js, jsPDF y html2canvas porque juntas permiten crear una aplicación funcional, responsive, con datos guardados, gráficos, alertas e informe final.

4. ¿Por qué usaste JSON Server?

Porque permite simular una API local y guardar datos en `db.json` sin crear un backend completo.

5. ¿Cómo se guardan los datos?

Los datos se envían desde JavaScript mediante fetch hacia JSON Server y quedan almacenados en `db.json`.

6. ¿Qué validaciones implementaste?

Validé nombre mínimo, correo válido, teléfono de exactamente 10 dígitos, selección de interés y textos mínimos en formularios.

7. ¿Qué evidencia demuestra que el formulario funciona?

La captura del registro correcto, la tabla actualizada y la ruta `localhost:3001/visitantes`.

8. ¿Qué evidencia demuestra que JSON Server está activo?

La captura de `http://localhost:3001/visitantes` mostrando datos en formato JSON.

9. ¿Qué error o reto corregiste durante el proceso?

Corregí la validación del teléfono y aseguré que el ID tenga fallback si `crypto.randomUUID` no funciona.

10. ¿Qué decisión técnica fue la más importante?

Usar JSON Server, porque permitió demostrar persistencia de datos durante la exposición.

11. ¿Qué parte del proyecto mejorarías en una nueva versión?

Migraría los datos a Firebase o Supabase y agregaría autenticación.

12. ¿Cómo harías el proyecto más accesible?

Mejoraría contraste, labels, textos alternativos y navegación con teclado.

13. ¿Cómo harías el proyecto más seguro?

Agregaría inicio de sesión, roles de usuario y validaciones desde backend.

14. ¿Qué aprendiste sobre validación y corrección?

Aprendí que validar evita guardar datos incorrectos y que cada corrección debe probarse con evidencia.

15. ¿Qué aprendiste sobre exposición y argumentación técnica?

Aprendí que no basta con mostrar que el proyecto funciona; también debo explicar por qué tomé cada decisión técnica.
