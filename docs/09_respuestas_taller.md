# Respuestas del taller

## Datos

- Estudiante: Doralb Franco
- Grupo: No especificado
- Fecha: 24/05/2026
- Modalidad: Individual

## Preguntas guia de ejecucion

1. La pagina carga correctamente?

Respuesta: Si. Despues de corregir los eventos y las funciones mal llamadas, la pagina principal `index.html` carga sin errores criticos.

2. El formulario permite registrar datos?

Respuesta: Si. El formulario permite registrar datos validos como responsable, producto, cantidad y dia. Cuando los datos son correctos, se agrega el registro a la tabla.

3. Aparecen errores en consola?

Respuesta: Antes de corregir, podian aparecer errores por variables o funciones mal nombradas, como `errors` y `renderTable`. Despues de la correccion, las pruebas logicas se ejecutan sin errores criticos.

4. Los botones responden?

Respuesta: Si. El boton de registrar agrega datos, el boton de datos de ejemplo carga registros solo al hacer clic y el boton limpiar elimina los registros y reinicia el resumen.

5. La tabla muestra datos coherentes?

Respuesta: Si. La tabla muestra numero de registro, responsable, producto, cantidad, dia y nivel de produccion. Tambien evita recorrer posiciones inexistentes del arreglo.

6. El resumen suma correctamente?

Respuesta: Si. El resumen calcula total de registros, total de cantidad y promedio usando valores numericos.

7. La pagina de pruebas muestra PASS o FAIL?

Respuesta: La pagina `tests.html` debe mostrar PASS en las pruebas principales despues de corregir `js/app.js`.

## Preguntas de analisis

1. Por que un error logico puede ser mas dificil de detectar que un error de sintaxis?

Respuesta: Porque un error logico permite que el programa se ejecute, pero entrega resultados incorrectos. En cambio, un error de sintaxis normalmente detiene la ejecucion y aparece directamente en consola.

2. Que ventajas tiene usar la consola del navegador durante la depuracion?

Respuesta: La consola ayuda a identificar mensajes de error, ubicar el archivo afectado, revisar valores y confirmar si las pruebas se ejecutan correctamente.

3. Por que es importante convertir los datos del formulario antes de calcular?

Respuesta: Porque los valores del formulario llegan como texto. Si no se convierten a numero, JavaScript puede concatenar en vez de sumar, generando totales y promedios incorrectos.

4. Que sucede cuando un ciclo recorre una posicion que no existe?

Respuesta: Se obtiene un valor indefinido. Si luego se intenta acceder a sus propiedades, el programa puede fallar o mostrar informacion incorrecta.

5. Como se evidencia que una correccion realmente funciono?

Respuesta: Se evidencia probando el caso corregido, revisando la consola, validando el resultado en pantalla y ejecutando `tests.html` para confirmar que las pruebas pasan.

## Conclusiones

El taller permitio identificar errores frecuentes de JavaScript, corregir validaciones, controlar mejor el flujo del programa, convertir datos del formulario y verificar el funcionamiento con pruebas. El sistema queda preparado para registrar produccion semanal, clasificar cantidades y calcular resumenes correctamente.
