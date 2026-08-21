# Simulador de Gestión de Procesos en Memoria

## Descripción del proyecto
Este proyecto es un simulador que imita cómo un sistema operativo administra la memoria RAM entre varios procesos que compiten por recursos limitados. Cada proceso creado por el usuario tiene un PID único, un nombre, una cantidad de memoria requerida (en MB) y una duración de ejecución (en segundos). El simulador cuenta con 1 GB de RAM disponible: si un proceso cabe en la memoria libre, se ejecuta de inmediato si no, se agrega a una cola de espera hasta que se libere suficiente memoria. Los procesos se ejecutan de forma concurrente mediante hilos (threading), y al finalizar su tiempo de ejecución liberan automáticamente su memoria, permitiendo que el sistema revise la cola y ejecute los procesos pendientes que ya quepan.

Integrantes:
- Yenifer Alejandra Cusanero
Hernández
- Jenifer Aracely Bal Parada

## Tecnologías implementadas
### Lenguaje de programación
Python 3

### Librerías utilizadas
threading (incluida en Python) para la ejecución concurrente de procesos
collections.deque (incluida en Python) para la cola de espera
rich: para la interfaz visual en consola (tablas, colores, barra de RAM)

## Instrucciones de instalación y uso
1. Clonar el repositorio:
git clone https://github.com/ycusaneroh-droid/Simulador-de-procesos-.git
cd Simulador-de-procesos-
2. Instalar la librería rich:
pip3 install rich --break-system-packages
3. Ejecutar el simulador:
python3 simulador.py
4. Usar el menú interactivo:
Opción 1: Crear un proceso nuevo (se pide nombre, memoria en MB y duración en segundos)
Opción 2: Actualizar/ver el estado actual de la memoria y los procesos
Opción 3: Salir del programa

## Capturas de pantalla
### Procesos en ejecución y en cola de espera
![Simulador en ejecución](captura%20simulador%20en%20proceso.jpeg)

### Estado de la memoria RAM
La barra de RAM en la parte superior de la pantalla muestra en tiempo real cuánta memoria está en uso (en verde, amarillo o rojo según el porcentaje) y cuánta sigue disponible.
