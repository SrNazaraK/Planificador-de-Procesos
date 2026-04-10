# Simulador de Planificación de CPU: FIFO, LIFO y Round Robin

Este proyecto consiste en un software de simulación para algoritmos de planificación de procesos desarrollado en C++. El sistema permite evaluar el comportamiento de tres modelos de gestión de CPU mediante el cálculo de métricas de tiempo, penalización y eficiencia de procesamiento.

## Especificaciones del Proyecto

El simulador ha sido diseñado para cumplir con los siguientes requerimientos técnicos:

* **Identificación de Actividades:** Soporte para nombres de procesos alfanuméricos (A, B, C, ..., Z, A1, B1, ...).
* **Entrada de Datos:** Capacidad de lectura automatizada desde archivos externos (CSV), procesando el tiempo inicial ($t_i$) y el tiempo de la actividad ($t$).
* **Gestión de RR:** Implementación de parámetro Quantum (Q) configurable por el usuario.
* **Salida de Datos:** Exportación de resultados detallados a un archivo de texto (.txt) con el desglose de cada método.

## Fórmulas y Métricas Utilizadas

Para cada actividad procesada, el programa ejecuta el cálculo automático de las siguientes variables:

1.  **Tiempo de Retorno (T):** $$T = t_f - t_i$$
2.  **Tiempo de Espera (E):** $$E = T \cdot t$$
3.  **Índice de Penalización (I):** $$I = t / T$$

Adicionalmente, se obtienen los promedios globales de T, E e I para cada método con el fin de realizar la comparación de rendimiento y determinar cuál algoritmo resulta óptimo para el conjunto de datos ingresado.

## Algoritmos Implementados

* **FIFO (First-In, First-Out):** Planificación no apropiativa basada estrictamente en el orden cronológico de llegada.
* **LIFO (Last-In, First-Out):** Planificación no apropiativa que selecciona el último proceso disponible en el sistema al momento de la liberación de la CPU.
* **Round Robin (RR):** Planificación apropiativa que asigna turnos de ejecución circulares basados en un Quantum de tiempo predefinido.

## Medición de Rendimiento Computacional

El programa integra un sistema de cronometría de alta precisión. Se mide de forma independiente el tiempo transcurrido desde el inicio hasta la finalización del cálculo para cada uno de los tres métodos por separado, mostrando el tiempo de ejecución en milisegundos o microsegundos según la carga de datos.

## Instrucciones de Uso

1.  **Configuración de Datos:** Asegurarse de que el archivo de entrada (ej. `Datos.csv`) se encuentre en la ruta especificada por el programa.
2.  **Compilación:** Utilizar un compilador de C++ estándar:
    ```bash
    g++ main.cpp -o simulador
    ```
3.  **Ejecución:** Iniciar el programa e introducir el valor del Quantum solicitado (ej. Q = 4 para el caso de estudio).
4.  **Resultados:** El programa mostrará las tablas comparativas en consola y generará simultáneamente el reporte final en un archivo `.txt`.

## Detalles de Entrega

* **Repositorio:** GitHub (Acceso Público).
* **Video Demostrativo:** Se incluye una prueba de funcionamiento procesando los datos adjuntos en el enunciado (Data.jpg) con un Quantum de 4.
* **Entorno de Desarrollo:** C++.

---

**Autor:** Santiago Carrasquero