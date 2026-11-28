# Evidencias de validación — Semana 2

- 19 pruebas nuevas del motor JavaScript aprobadas; 14 pruebas Python de lineales aprobadas; prueba previa JavaScript de lineales aprobada.
- 12 escenarios, 72 ejecuciones incluidas referencias y 4621 registros. Los resultados reproducibles están en `experimentos_semana2.json`.
- SQLite: doce simulaciones recuperadas tras cerrar y reabrir las conexiones; relanzamiento con Node desde parámetros recuperados idéntico al registro; integridad referencial sin infracciones. `python -m unittest test_persistencia -v` reproduce esta evidencia.
- Interfaz Chromium: cuatro módulos, doce ejecuciones, comparación de escenarios y exportación JSON verificados con los archivos JavaScript incorporados al DOM. La navegación de red está restringida en el entorno de prueba; IndexedDB en un origen publicado y el despliegue real de Pages se deben comprobar desde el repositorio del equipo.
- Resultados a interpretar: Jacobi y Gauss-Seidel no alcanzan tolerancia con q=1e-6 en 1000 iteraciones. RK2 pierde precisión con excitación intensa. Lagrange y Newton amplifican ruido en nodos agrupados. Romberg de siete niveles no garantiza mayor exactitud que Simpson refinado en la respuesta oscilatoria.

## Verificación de entradas y desarrollo en pantalla
- `node test_entradas.js`: 18 pruebas adicionales aprobadas, con variación de parámetros en las cuatro familias de casos y rechazo de valores no admisibles. El caso k=10⁻²⁰ mantiene la distancia de referencia de 12,5 m en frenado.
- Chromium con recursos incorporados: 12 escenarios, 72 fichas de procedimiento, 4 entradas personalizadas y 4 rechazos comprobados. `evidencia_entradas.json` contiene los resultados. La navegación de red y la persistencia IndexedDB publicada siguen pendientes de prueba en el origen GitHub Pages.
- Los 12 resultados base y la recuperación SQLite coinciden exactamente con el conjunto de experimentos previo.
