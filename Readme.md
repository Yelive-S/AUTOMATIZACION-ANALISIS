# AUTOMATIZACION ANALISIS

## Descripción del Proyecto
El Automatizador de Producción Ganadera es un programa desarrollado en Python que permite registrar, analizar y almacenar la producción de leche de un animal durante un periodo de tres días.

Este sistema simula un proceso básico de control productivo en el sector ganadero, facilitando la recolección de datos, el cálculo automático de resultados y la generación de reportes escritos.

El programa está orientado a la automatización de tareas simples, reduciendo errores humanos y mejorando la organización de la información.

## Objetivo General
Desarrollar una herramienta básica en Python que permita registrar datos de producción, realizar cálculos automáticos, generar reportes estructurados y aplicar conceptos fundamentales de programación.

## Objetivos Específicos
- Capturar información ingresada por el usuario mediante consola.
- Calcular el total de producción de leche.
- Obtener el promedio diario de producción.
- Clasificar el rendimiento del animal.
- Generar un archivo de reporte automáticamente.

## Funcionalidades del Programa
El sistema realiza las siguientes acciones:

1. Solicita el nombre del animal.
2. Pide la cantidad de leche producida durante 3 días.
3. Calcula el total de producción.
4. Calcula el promedio diario.
5. Evalúa el rendimiento:
   - Si el promedio es menor a 8 litros: Producción baja
   - Si el promedio es igual o mayor a 8 litros: Producción adecuada
6. Muestra los resultados en pantalla.
7. Genera un archivo de texto con el reporte final.

## Estructura del Proyecto

Automatizador_Produccion_Ganadera/
│
├── main.py
├── bitacora.md
├── reporte_produccion.txt
└── capturas/


## Descripción de Archivos
- main.py: contiene el programa principal con toda la lógica del sistema.
- bitacora.md: registro de avances, errores, soluciones y aprendizajes.
- reporte_produccion.txt: archivo generado automáticamente con los resultados.
- capturas/: carpeta para evidencias del funcionamiento.

## Cómo Ejecutar el Proyecto
1. Abre la carpeta del proyecto en Visual Studio Code.
2. Verifica que tengas Python instalado.
3. Ejecuta el archivo principal con el comando:
   python main.py
4. Ingresa los datos solicitados.
5. Revisa los resultados en pantalla.
6. Abre el archivo reporte_produccion.txt para ver el reporte guardado.

## Lógica del Sistema
El programa utiliza entrada de datos con input(), conversión de datos con float(), operaciones matemáticas básicas, estructuras condicionales (if-else) y manejo de archivos para guardar información.

Fórmulas aplicadas:
- Total = dia1 + dia2 + dia3
- Promedio = total / 3

## Ejemplo de Salida
----- REPORTE FINAL -----
Animal: Vaca Lola
Total producido: 27.5 litros
Promedio diario: 9.16 litros
Estado: Producción adecuada

## Ejemplo de Archivo Generado
REPORTE DE PRODUCCIÓN GANADERA
Animal: Vaca Lola
Total producido: 27.5 litros
Promedio diario: 9.16 litros
Estado: Producción adecuada

## Posibles Mejoras Futuras
- Validación de datos.
- Manejo de más días de producción.
- Uso de funciones.
- Interfaz gráfica.
- Integración con bases de datos.

## Tecnologías Utilizadas
Python 3 y manejo de archivos de texto.

## Autor
Yesica Vélez