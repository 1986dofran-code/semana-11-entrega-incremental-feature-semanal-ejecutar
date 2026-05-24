# Matriz de pruebas

Completa esta tabla durante la actividad. Debes registrar pruebas antes y despues de corregir.

| No. | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido antes | Ajuste realizado | Resultado despues | Evidencia |
|---:|---|---|---|---|---|---|---|
| 1 | Cargar la pagina principal | Abrir `index.html` | La pagina carga sin errores criticos | Los datos de ejemplo se cargaban al iniciar por evento mal asignado | Se paso la funcion `cargarDatosEjemplo` como referencia al evento | La pagina carga y espera acciones del usuario | `evidencias/captura_04_sistema_funcionando.png` |
| 2 | Registrar datos validos | Ana, leche, 25, lunes | Se agrega registro y aparece mensaje correcto | No permitia registrar porque `errores.length >= 0` siempre era verdadero | Se cambio la condicion a `errores.length > 0` | Registro agregado correctamente | `evidencias/captura_04_sistema_funcionando.png` |
| 3 | Responsable corto | Al, leche, 25, lunes | Mensaje de error por responsable corto | Detectaba el error, pero el flujo general no era correcto | Se mantuvo la validacion y se corrigio el flujo de errores | Muestra mensaje de responsable corto | `evidencias/captura_02_error_consola.png` |
| 4 | Producto vacio | Ana, sin producto, 25, lunes | Mensaje de error por producto vacio | Se usaba asignacion `=` y podia mutar el dato | Se cambio a comparacion estricta `===` | Muestra mensaje de producto vacio sin alterar datos | `evidencias/captura_03_codigo_corregido.png` |
| 5 | Cantidad cero | Ana, leche, 0, lunes | Mensaje de error por cantidad invalida | Lanzaba ReferenceError por usar `errors` en vez de `errores` | Se corrigio el nombre del arreglo y se valido cantidad numerica | Muestra mensaje de cantidad invalida | `evidencias/captura_03_codigo_corregido.png` |
| 6 | Dia vacio | Ana, leche, 25, sin dia | Mensaje de error por dia vacio | La validacion existia, pero el flujo de registro siempre se detenia | Se corrigio la condicion principal de errores | Muestra mensaje de dia obligatorio | `evidencias/captura_04_sistema_funcionando.png` |
| 7 | Clasificacion alta | Leche, 25 | Nivel Alta | La condicion `cantidad = 0` alteraba el valor recibido | Se cambio a comparacion/control `cantidad <= 0` | Retorna Alta para leche 25 | `evidencias/captura_04_sistema_funcionando.png` |
| 8 | Clasificacion media | Maiz, 50 | Nivel Media | La clasificacion fallaba por asignacion dentro del `if` | Se corrigio la condicion de cantidad | Retorna Media para maiz 50 | `evidencias/captura_05_tests_aprobados.png` |
| 9 | Cargar datos de ejemplo | Clic en boton | Se cargan registros al hacer clic | La funcion se ejecutaba al cargar la pagina | Se cambio `cargarDatosEjemplo()` por `cargarDatosEjemplo` | Los ejemplos se cargan solo con clic | `evidencias/captura_04_sistema_funcionando.png` |
| 10 | Limpiar registros | Clic en boton | Tabla queda vacia y resumen vuelve a cero | Error por llamar `renderTable()` que no existe | Se corrigio a `renderTabla()` | Tabla vacia y resumen en cero | `evidencias/captura_04_sistema_funcionando.png` |
| 11 | Ejecutar tests | Abrir `tests.html` | Pruebas aprobadas | Varias pruebas fallaban por errores logicos y de referencia | Se corrigieron validaciones, clasificacion, ciclo y resumen | Pruebas logicas aprobadas | `evidencias/captura_05_tests_aprobados.png` |

## Recomendacion

En la columna Evidencia puedes escribir el nombre del archivo de captura, por ejemplo:

```txt
evidencias/captura_03_codigo_corregido.png
```
