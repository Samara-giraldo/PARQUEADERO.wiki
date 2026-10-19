# Funcionamiento del sistema

El sistema administra un parqueadero de 40 celdas y permite registrar la entrada y salida de vehículos.

## Proceso de funcionamiento

1. El usuario abre el cliente en la consola.
2. Ingresa la placa del vehículo y el número de celda.
3. El cliente envía la información al servidor.
4. El servidor procesa la operación y actualiza el estado del parqueadero.
5. La información se guarda en el archivo `estado.txt`.
6. El visualizador de Python muestra las celdas libres y ocupadas.

## Visualización

Las celdas se representan mediante colores:

- Verde para las celdas libres.
- Rosado o rojo para las celdas ocupadas.

En las celdas ocupadas se muestra la placa del vehículo y su hora de entrada.

De esta manera, el usuario puede identificar fácilmente el estado del parqueadero.
