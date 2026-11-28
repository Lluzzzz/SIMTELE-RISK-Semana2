# SIMTELE-RISK | Semana 2

Universidad Mayor de San Andrés · Carrera de Informática · Métodos Numéricos · 2026.

Laboratorio educativo de modelación y simulación del transporte por cable. Los parámetros son sintéticos; no son mediciones ni instrucciones operativas de Mi Teleférico.

## Abrir y publicar

- GitHub Pages: subir el contenido de esta carpeta a la raíz de un repositorio público, rama `main`. En Settings → Pages, elegir Deploy from a branch, `main`, `/(root)`, Save. La página `index.html` usa recursos relativos y ejecuta el cálculo en JavaScript; no requiere servidor Python. El enlace aparece en Settings → Pages.
- Local: abrir terminal en la carpeta, ejecutar `py app.py` (Windows) o `python3 app.py` (Linux/macOS), y abrir http://127.0.0.1:8000. El servidor utiliza SQLite, incluido en Python. Los cálculos siguen ejecutándose en el navegador.

## Módulos y métodos

| Caso | Métodos |
|---|---|
| Detención | RK2 punto medio, RK4, trapecio compuesto, Simpson 1/3 compuesto, Romberg, bisección, Newton-Raphson, secante |
| Deterioro | Jacobi, Gauss-Seidel, LU con pivoteo, gradiente conjugado, Thomas de referencia, bisección, Newton-Raphson, secante |
| Oscilaciones | RK2, RK4, trapecio, Simpson, Romberg |
| Sensores | Lagrange, Newton por diferencias divididas, spline cúbico natural |

Los tres escenarios de cada caso son ejecutables. Seleccionar escenario, modificar parámetros, ejecutar y comparar. El criterio de parada de raíces combina residuo y cambio relativo (o cero exacto); el de lineales usa residuo relativo. Integración: cuatro refinamientos compuestos y siete niveles Romberg. EDO: horizonte fijo con paso T/n, error final y máximo. Interpolación: RMSE y error máximo sobre puntos excluidos. Las magnitudes de familias diferentes no se comparan directamente.

## Persistencia

En GitHub Pages, IndexedDB contiene seis almacenes y conserva los registros por origen y perfil del navegador. En el servidor local `app.py` se usa SQLite con seis tablas y claves foráneas. No hay sincronización entre usuarios ni entre los dos motores de almacenamiento. El historial se conserva al cerrar la pestaña y abrir el mismo origen/perfil, siempre que no se borren los datos del navegador. En local el archivo `simtele.sqlite3` permanece en disco.

1. Ejecutar un caso, pulsar Guardar experimento.
2. Recargar, abrir Historial, buscar el caso y seleccionar Abrir.
3. Verificar parámetros, tablas y gráficos; pulsar Relanzar para recalcular y comparar el resultado completo.
4. Exportar JSON para respaldo y portabilidad manual.

## Pruebas

`node test_semana2.js` (19 verificaciones nuevas); `node test_motor_web.js` (lineales); `py -m pip install -r requirements.txt` y `py -m unittest test_motor -v` (14 pruebas previas); `py -m unittest test_persistencia -v` (guardar, cerrar conexiones, recuperar y relanzar los doce casos con Node). El archivo `evidencia_persistencia.json` registra los conteos de la prueba. Los datos de referencia de todos los escenarios se encuentran en `experimentos_semana2.json` y en el Excel; `schema.sql` conserva el diseño PostgreSQL y `database.py` contiene las migraciones SQLite efectivamente utilizadas.

## Estructura

- `index.html`, `interfaz.js`: navegación, entradas, resultados y gráficos.
- `motor-web.js`: motor lineal de semana 1; `integracion.js`: métodos y modelos de semana 2.
- `historial.js`: IndexedDB / cliente de API; `app.py`, `database.py`: servicio y almacenamiento SQLite local.
- `motor.py`: referencia Python para sistemas lineales; pruebas y contraste previos.
- `der.png`, `schema.sql`: diseño de datos. Excel de las dos semanas y experimentos JSON.

## Límites

El modelo no está conectado a dispositivos físicos. Los valores de referencia de integración en viento se verifican con Simpson de 16384 y 32768 subintervalos sobre la respuesta analítica. La no convergencia de Jacobi/Gauss-Seidel bajo mal condicionamiento, la amplificación del ruido con nodos agrupados y la pérdida de precisión con paso grande son resultados del estudio, no fallos ocultados. La validación final y defensa corresponden a semana 3.

## Desarrollo interactivo y entradas
Cada parámetro presenta símbolo, unidad, significado y dominio. Después de ejecutar, la sección Desarrollo del modelo sustituye los valores de la entrada vigente en las expresiones de referencia. El selector de algoritmo muestra recurrencia, primer paso o refinamiento, resultados, tablas completas e interpretación por método; las conclusiones comparan únicamente magnitudes de una misma familia. Los escenarios editados se identifican como configuraciones personalizadas. Al modificar una entrada se oculta el resultado anterior hasta ejecutar nuevamente. Los sensores se generan sintéticamente con n, amplitud de ruido y agrupamiento editables; la calibración lineal conserva un vector exacto fijo y genera b=Au* para verificar los algoritmos, y el deterioro temporal usa D0 independiente. `node test_entradas.js` reproduce 18 pruebas adicionales (9 configuraciones válidas, 8 rechazos y un control de tolerancia/límite). Se usa una expansión estable para kT pequeño en la referencia de frenado, evitando cancelación numérica cerca de k=0.
