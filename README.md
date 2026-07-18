# Flujo-de-control
Implementar un programa de calificación de estudiantes en C++
Este programa, escrito en C++, utiliza bucles (for) para permitir al
usuario introducir el nombre y las 4 calificaciones de una cantidad "n"
de estudiantes definida por el usuario. Por cada estudiante se calcula
el promedio de sus 4 notas y se determina su estatus: *Aprobado* si
el promedio es mayor o igual a 70, o *Reprobado* en caso contrario.

Al finalizar la carga de datos, el programa muestra una tabla
formateada (usando setw() de la librería <iomanip>) con todos los
estudiantes, sus notas, su promedio y su estatus.

### Estructura del programa

- *Bucle externo (for i)*: recorre cada uno de los n estudiantes.
- *Bucle interno (for j)*: recorre las 4 notas de cada estudiante.
- *Arreglos*: nombres[], notas[][4], promedios[] y estatus[]
  almacenan los datos para poder imprimir la tabla final.
- *Validación*: se rechaza una cantidad de estudiantes menor o igual
  a 0 y se vuelve a pedir el dato.

## Cómo compilar y ejecutar

bash
g++ -o promedios promedios.cpp
./promedios


## Capturas de pantalla
![image alt](https://github.com/ro-lodc/Flujo-de-control/blob/main/5fcd2647-09b3-485d-9d49-b0ea32b8904d.jpg?raw=true)
![image alt](https://github.com/ro-lodc/Flujo-de-control/blob/main/6a0b81b7-4b3e-4da2-951d-2845a5b20c80.jpg?raw=true)
