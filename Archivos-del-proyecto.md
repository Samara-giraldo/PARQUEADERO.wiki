# Archivos del proyecto

El proyecto está organizado en dos carpetas principales, `src` y `python`, además de algunos archivos que permiten compilar, conectar y organizar el sistema.

## 1. Carpeta `src/`

Esta carpeta contiene los archivos principales desarrollados en C++.

- **`Servidor.cpp`**: se encarga de recibir las solicitudes del cliente, procesar las operaciones y actualizar la información del parqueadero.

- **`Cliente.cpp`**: permite al usuario ingresar la placa del vehículo y el número de celda desde la consola, y enviar la información al servidor.

- **`Parqueadero.h`**: contiene las definiciones necesarias para manejar la información y el funcionamiento de las celdas del parqueadero.

- **`parqueadero.i`**: es el archivo utilizado por SWIG para conectar el código de C++ con Python.

## 2. Carpeta `python/`

Esta carpeta contiene el archivo encargado de mostrar la información del parqueadero mediante una interfaz gráfica.

- **`visualizador.py`**: muestra las 40 celdas del parqueadero y permite identificar cuáles están libres y cuáles ocupadas. También presenta la placa del vehículo y su hora de entrada.

## 3. Archivos principales

Estos archivos se encuentran en la carpeta principal del proyecto.

- **`setup.py`**: contiene la configuración necesaria para compilar la conexión entre C++ y Python mediante SWIG.

- **`.gitignore`**: indica qué archivos y carpetas no deben incluirse en el control de versiones, como los ejecutables, archivos temporales y elementos generados durante la compilación.

- **`README.md`**: contiene la información general del proyecto, sus características y las tecnologías utilizadas.

## 4. Archivo `estado.txt`

Este archivo guarda la información del parqueadero. El servidor lo actualiza cuando se realizan operaciones que modifican el estado de las celdas y lo lee al iniciarse nuevamente para recuperar los datos almacenados.

## Resumen

Cada archivo cumple una función dentro del sistema. C++ se encarga del funcionamiento principal del parqueadero, Python permite visualizar su estado, SWIG conecta ambos lenguajes y `estado.txt` permite guardar y recuperar la información.
