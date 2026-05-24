# Bitacora de depuracion

## Datos del estudiante

- Nombre: Doralb Franco
- Grupo: No especificado
- Fecha: 24/05/2026
- Trabajo individual o pareja: Individual
- Integrante 2, si aplica: No aplica

## Tabla de errores encontrados

| No. | Error encontrado | Tipo de error | Archivo y linea aproximada | Como lo detecte | Correccion aplicada | Prueba realizada | Estado final |
|---:|---|---|---|---|---|---|---|
| 1 | Se usaba asignacion en vez de comparacion para validar producto vacio | Logico | `js/app.js`, funcion `validarRegistro` | Lectura del codigo y prueba de producto vacio | Cambiar `datos.producto = ""` por `datos.producto === ""` | Validar registro sin producto | Corregido |
| 2 | La validacion de cantidad usaba `errors` en vez de `errores` | Referencia | `js/app.js`, funcion `validarRegistro` | Consola y pruebas automatizadas | Cambiar `errors.push` por `errores.push` | Validar cantidad cero | Corregido |
| 3 | La cantidad del formulario llegaba como texto | Tipo | `js/app.js`, funcion `obtenerDatosFormulario` | Revision del input y del resumen | Convertir con `Number(...)` | Registrar cantidad 25 y revisar resumen | Corregido |
| 4 | La clasificacion asignaba cero dentro del `if` | Logico | `js/app.js`, funcion `clasificarCantidad` | Pruebas de clasificacion alta y media | Cambiar la asignacion por una condicion real | Clasificar leche 25 y maiz 50 | Corregido |
| 5 | El formulario siempre mostraba error porque `errores.length >= 0` siempre se cumple | Flujo | `js/app.js`, funcion `registrarProduccion` | Prueba con datos validos | Cambiar a `errores.length > 0` | Registrar Ana, leche, 25, lunes | Corregido |
| 6 | El ciclo de la tabla recorria una posicion inexistente | Logico | `js/app.js`, funcion `renderTabla` | Lectura del `for` y error potencial con `item` indefinido | Cambiar `i <= registros.length` por `i < registros.length` | Cargar ejemplos y renderizar tabla | Corregido |
| 7 | El resumen sumaba cantidades como texto | Tipo | `js/app.js`, funcion `calcularResumen` | Prueba de suma 10 + 15 + 5 | Iniciar total en `0` y sumar con `Number(...)` | Calcular total 30 y promedio 15 | Corregido |
| 8 | El boton limpiar llamaba una funcion inexistente | Referencia | `js/app.js`, funcion `limpiarTodo` | Lectura y consola | Cambiar `renderTable()` por `renderTabla()` | Cargar datos y luego limpiar | Corregido |
| 9 | El boton de ejemplo ejecutaba la funcion al cargar la pagina | Evento | `js/app.js`, funcion `inicializarEventos` | Observacion del comportamiento inicial | Cambiar `cargarDatosEjemplo()` por `cargarDatosEjemplo` | Abrir pagina y luego hacer clic en el boton | Corregido |

## Reflexion tecnica

Responde con tus propias palabras.

1. Cual fue el error mas dificil de identificar y por que?

Respuesta: El error mas dificil fue el uso de asignacion dentro de condiciones, porque el codigo no siempre produce un error visible en consola, pero cambia el valor y altera la logica del programa.

2. Que utilidad tuvo la consola del navegador?

Respuesta: La consola permitio identificar errores de referencia, como variables o funciones con nombres incorrectos, y tambien confirmar si las pruebas pasaban despues de corregir.

3. Que aprendiste sobre el control de flujos en JavaScript?

Respuesta: Aprendi que las condiciones deben escribirse con cuidado, porque una comparacion incorrecta puede detener el registro, cambiar un valor o producir clasificaciones equivocadas.

4. Que buenas practicas aplicarias en tu proximo proyecto?

Respuesta: Aplicaria pruebas frecuentes, nombres consistentes de variables y funciones, conversion clara de datos del formulario y revision ordenada de cada cambio antes de continuar.
