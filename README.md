# Caracterizacion de Termoresistencia mediante Ciclos de Temperatura

Este repositorio contiene el dataset y las herramientas de analisis para la caracterizacion experimental de una resistencia termica de aproximadamente 2.2k Ohms. El experimento se basa en la medicion de voltaje a traves de un divisor de tension, utilizando sensores de referencia digital y capacitiva para validar la temperatura del entorno.

## Descripcion del Proyecto

El objetivo principal es determinar la curva de transferencia y el comportamiento termico de una resistencia variable frente a cambios controlados de temperatura. Para asegurar la precision de las lecturas, se implementaron dos sensores de referencia:
1. **DS18B20**: Sensor digital con protocolo OneWire, utilizado por su alta precision en medios liquidos o aire.
2. **DHT22**: Sensor digital para medicion de temperatura y humedad ambiental.



El circuito consiste en un divisor de voltaje alimentado con 3.258V, compuesto por una resistencia fija de precision (9790 Ohms) y la termoresistencia bajo prueba conectada a un pin ADC (GPIO26).

## Estructura del Dataset

Los datos se presentan en 20 archivos CSV que documentan 5 ciclos completos de operacion. Cada ciclo incluye una fase de calentamiento (up) y una de enfriamiento (down).

### Listado de Archivos (20 items)

**Sensor de Referencia 1: DS18B20**
* `1_up_ds18b20`, `1_down_ds18b20`
* `2_up_ds18b20`, `2_down_ds18b20`
* `3_up_ds18b20`, `3_down_ds18b20`
* `4_up_ds18b20`, `4_down_ds18b20`
* `5_up_ds18b20`, `5_down_ds18b20`

**Sensor de Referencia 2: DHT22**
* `1_up_dht22`, `1_down_dht22`
* `2_up_dht22`, `2_down_dht22`
* `3_up_dht22`, `3_down_dht22`
* `4_up_dht22`, `4_down_dht22`
* `5_up_dht22`, `5_down_dht22`

## Adquisicion de Datos

El control de los sensores y la lectura del ADC se realizaron mediante MicroPython. El script implementado permite:
* Escaneo automatico de dispositivos OneWire.
* Conversion y lectura de temperatura con tiempos de espera optimizados (750ms para DS18B20).
* Calculo en tiempo real de la resistencia mediante la ecuacion del divisor de tension.
* Almacenamiento local en formato CSV con estampa de tiempo.

## Requisitos para el Analisis

Para ejecutar la libreta de procesamiento de datos `.ipynb`, se requieren las siguientes librerias de Python:
* pandas
* numpy
* matplotlib

## Metodologia de Analisis

La libreta de Jupyter incluida realiza las siguientes tareas:
1. Limpieza y consolidacion de los 20 archivos CSV.
2. Sincronizacion de datos de voltaje vs. temperatura.
3. Calculo de la curva de ajuste (polinomial o exponencial).
4. Analisis de histeresis para evaluar la diferencia de comportamiento entre los procesos de calentamiento y enfriamiento.
