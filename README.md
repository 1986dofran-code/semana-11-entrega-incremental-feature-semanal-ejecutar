# Semana 11 - Taller practico JavaScript

## Datos del estudiante

- Estudiante: Doralb Franco
- Grupo: No especificado
- Fecha: 24/05/2026
- Modalidad: Individual

## Nombre del proyecto

Control de produccion semanal

## Descripcion

Este proyecto corresponde al taller practico de la semana 11 sobre errores frecuentes en JavaScript, depuracion sistematica y control de flujos.

La aplicacion permite registrar la produccion semanal de productos como leche, maiz, cafe y huevos. El usuario puede ingresar el responsable, el producto, la cantidad y el dia de produccion. Despues, el sistema valida la informacion, clasifica la cantidad como Baja, Media o Alta, muestra los registros en una tabla y calcula un resumen general.

## Objetivo del taller

Corregir errores intencionales en el archivo `js/app.js`, probar el funcionamiento del sistema y documentar el proceso de depuracion.

## Funcionalidades corregidas

- Validacion del responsable con minimo 3 caracteres.
- Validacion de producto obligatorio.
- Validacion de cantidad numerica mayor que cero.
- Validacion de dia obligatorio.
- Clasificacion de cantidad segun el producto.
- Registro correcto de datos en la tabla.
- Calculo de total de registros, total de cantidad y promedio.
- Carga de datos de ejemplo solo al hacer clic en el boton.
- Limpieza correcta de registros y resumen.
- Ejecucion correcta de pruebas en `tests.html`.

## Errores encontrados y corregidos

| No. | Error | Tipo | Correccion |
|---:|---|---|---|
| 1 | Uso de asignacion `=` en lugar de comparacion para validar producto | Logico | Se cambio a comparacion estricta `===` |
| 2 | Variable `errors` inexistente | Referencia | Se corrigio por `errores` |
| 3 | Cantidad recibida como texto | Tipo | Se convirtio con `Number(...)` |
| 4 | Asignacion dentro de la condicion de clasificacion | Logico | Se corrigio la condicion para no alterar la cantidad |
| 5 | Condicion `errores.length >= 0` siempre verdadera | Flujo | Se cambio a `errores.length > 0` |
| 6 | Ciclo recorria una posicion inexistente | Logico | Se cambio `<=` por `<` |
| 7 | Total de cantidad iniciaba como texto | Tipo | Se inicio en `0` y se sumaron numeros |
| 8 | Funcion `renderTable()` no existia | Referencia | Se corrigio por `renderTabla()` |
| 9 | Funcion de ejemplo se ejecutaba al cargar la pagina | Evento | Se paso la funcion como referencia al evento |

## Estructura del proyecto

```txt
semana11_taller_practico_js_estudiante/
|-- README.md
|-- index.html
|-- tests.html
|-- css/
|   |-- styles.css
|-- js/
|   |-- app.js
|   |-- tests.js
|-- docs/
|   |-- 01_leccion_taller.md
|   |-- 02_guia_vs_code.md
|   |-- 03_matriz_pruebas.md
|   |-- 04_bitacora_depuracion.md
|   |-- 05_capturas_y_consola.md
|   |-- 06_rubrica.md
|   |-- 07_checklist_entrega.md
|   |-- 08_enunciado_moodle.md
|   |-- 09_respuestas_taller.md
|   |-- 10_revision_punto_por_punto.md
|-- evidencias/
|   |-- README.md
|   |-- plantilla_evidencias.md
|   |-- lista_capturas.txt
|-- entrega/
|   |-- instrucciones_entrega.txt
```

## Como ejecutar el proyecto

1. Abrir la carpeta del proyecto en Visual Studio Code.
2. Abrir el archivo `index.html` en el navegador.
3. Probar el formulario con datos validos e invalidos.
4. Abrir `tests.html` para revisar las pruebas.
5. Abrir la consola del navegador con `F12` para confirmar que no existan errores criticos.

## Datos de prueba sugeridos

| Caso | Datos |
|---|---|
| Registro valido | Ana Perez, leche, 25, lunes |
| Responsable invalido | Al, leche, 25, lunes |
| Producto vacio | Ana Perez, sin producto, 25, lunes |
| Cantidad invalida | Ana Perez, leche, 0, lunes |
| Dia vacio | Ana Perez, leche, 25, sin dia |

## Resultado esperado

El sistema debe permitir registrar producciones validas, rechazar datos incorrectos, clasificar la cantidad registrada, actualizar la tabla, calcular el resumen y superar las pruebas de `tests.html`.

## Documentacion incluida

- `docs/03_matriz_pruebas.md`: matriz de pruebas diligenciada.
- `docs/04_bitacora_depuracion.md`: errores encontrados y soluciones aplicadas.
- `docs/07_checklist_entrega.md`: checklist de verificacion.
- `docs/09_respuestas_taller.md`: respuestas del taller y conclusiones.
- `docs/10_revision_punto_por_punto.md`: revision final carpeta por carpeta.
- `evidencias/plantilla_evidencias.md`: guia de capturas requeridas.

## Evidencias

La carpeta `evidencias/` contiene la plantilla y la lista de capturas. Actualmente estan incluidas 5 capturas reales y falta 1 captura para completar todas las evidencias visuales.

Nombres sugeridos:

```txt
captura_01_vscode.png
captura_02_error_consola.png
captura_03_codigo_corregido.png
captura_04_sistema_funcionando.png
captura_05_tests_aprobados.png
captura_06_consola_pass.png
```

## Archivo de entrega

El ZIP final para entregar es:

```txt
Semana11_TallerPractico_FrancoDoralb.zip
```

## Conclusion

El taller permitio aplicar depuracion sistematica, revisar errores comunes en JavaScript, corregir problemas de logica, referencia, tipos de datos, ciclos y eventos, y comprobar el funcionamiento mediante pruebas.
