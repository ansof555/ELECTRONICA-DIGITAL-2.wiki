SISTEMA DE REFLEJOS CON MODO SIMON - ESP32

Este proyecto consiste en un sistema interactivo implementado en ESP32 que evalúa los reflejos de uno o dos jugadores mediante estímulos visuales (LEDs) y sonoros (buzzer). El sistema incluye un modo adicional tipo "Simon Dice", donde el jugador debe memorizar y repetir una secuencia generada aleatoriamente.

Características principales

Modo individual y multijugador.
Selección de modo mediante conteo de pulsaciones.
Generación de tiempos aleatorios para evitar anticipación.
Medición precisa del tiempo de reacción usando time.ticks_ms().
Sistema de puntuación basado en velocidad y penalización por error.
Implementación de debounce por software.
Interrupción del sistema mediante botón de finalización.
Modo Simon con secuencia incremental.
Lógica del Sistema

El usuario selecciona el modo.
Se genera una espera aleatoria entre 1 y 10 segundos.
Se activa un estímulo (LED o buzzer).
Se mide el tiempo de reacción (máximo 3 segundos).
Se asignan puntos según rapidez.
En modo Simon se genera una secuencia acumulativa.
Componentes Utilizados

ESP32
3 LEDs
1 buzzer
8 botones para jugadores
2 botones de control (Simon y Fin)
Control de Rebote (Debounce) Se implementó debounce por software con una ventana de estabilidad de 50 ms para evitar múltiples detecciones por rebote mecánico.

Sistema de Puntaje

Acierto: puntos proporcionales a la rapidez.
Error: penalización de -50 puntos.
Sin respuesta: 0 puntos.
