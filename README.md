# Laboratorio 3 - IO Performance

## 1. Especificaciones del equipo

### Tecnología de Almacenamiento

|       FriendlyName        | MediaType |  BusType |
|---------------------------|-----------|----------| 
|SAMSUNG MZVL4256HBJD-00BTW |    SSD    |   NVMe   |


### Tabla de caracterización de mi equipo en el cual ejecuté el experimento

|         Componente           |       Especificación        |
|------------------------------|-----------------------------|
| Sistema Operativo            | Windows 11                  |
| CPU                          | AMD Ryzen 5 7520U @ 2.80GHz |
| Arquitectura y Núcleos       | x64 / 4 núcleos físicos     |
| RAM                          | 8 GB                        |
| Tecnología de Almacenamiento | SSD NVMe                    |
| Carga de CPU en Reposo       | 3%                          |



## 2. Resultados del experimento

A continuación se muestran las gráficas generadas a partir del notebook:

### Gráfica 1: 
![Ventaja acceso secuancial sobre aleatorio](images/fig_speedup.png)

### Gráfica 2: 
![Throughput por tamaño de bloque](images/fig_throughput.png)

### Gráfica 3: 
![Tiempo por tamaño de bloque](images/fig_tiempo_empirico.png)

### Gráfica 4: 
![Tiempo empírico vs Tiempo teórico (Aleatorio)](images/fig_tiempo_teoria_vs_practica_aleatorio.png)

### Gráfica 5:
![Tiempo empírico vs Tiempo teórico (Secuencial)](images/fig_tiempo_teoria_vs_practica_secuencial.png)
---

## Conclusión 
La información en disco se almacena en bloques, en este labpratorio se evidenció que el tamaño del bloque afecta el desempeño ya que al tener bloques más grandes permiten transferir más datos por operación. El acceso secuencial es más eficiente que el aleatorio ya que se leen los datos de forma continua y se reduce el impacto de la latencia el cual es mayor en el aleatorio gracias a los saltos, lo cual incrementa el tiempo de acceso incluso en un SSD. Por ejemplo, en los resultados obtenidos el acceso secuencial alcanzo 3657 MiB/s con bloques de  256K, a comparacion del aleatorio que alcanzo 3540MiB/s, pero la mayor ventaja la podemos observar en bloques de 16K cuando el acceso secuencial fue de aproximadamente 1.77 veces superior a comparacion del aleatorio. Por otro lado, el modelo teórico logro una aproximación al comportamiento real en varios casos, especialmente en el acceso aleatorio, pero en el  secuencial si hubo gran diferencia, esta puede deberse a factores como lo son la sobrecarga del sistema operativo, el uso de cache, entre otras limitaciones del sistema. Teniendo en cuentas estos resultados y analisis, en un sistema real con base de datos tomaria la decision de diseñar soluciones que favorezcan el acceso secuencial y el uso de bloques grandes para obtener un mejor desempeño.


## Preguntas de cierre

### ¿Cuántas veces más rápido fue el acceso secuencial respecto al aleatorio en su equipo? ¿Ese resultado era el esperado según la teoría?
Con base en los resultados, el acceso secuencial fue hasta aproximadamente 1.77 veces más rápido que el acceso aleatorio, en bloques de 16 KB. En otros tamaños de bloque, la diferencia fue menor, acercándose a valores cercanos a 1 en bloques grandes como 256 KB.
Este resultado es acorde con la teoría, ya que se espera que el acceso secuencial tenga mejor rendimiento debido a que reduce el número de accesos al y minimiza el impacto de la latencia.

### ¿Qué ocurrió con el throughput del acceso aleatorio a medida que aumentó el tamaño de bloque? ¿Por qué cree que sucede eso?
El throughput del acceso aleatorio aumentó a medida que creció el tamaño de bloque. Pasó de aproximadamente 248 MiB/s en 4KB a 3540 MiB/s en 256KB.
Esto pasa porque bloques más grandes permiten transferir más datos por cada operación de lectura, reduciendo la cantidad de accesos necesarios y mermando el costo de la latencia.

### Un caso en los resultados donde la medición empírica se alejó del modelo teórico. ¿A qué factor atribuye esa diferencia?
Un caso claro donde la medición empírica se aleja del modelo teórico es en el acceso secuencial con bloques de 4 KB, donde el throughput real fue cercano a 272 MiB/s, muy por debajo del valor teórico de aproximadamente 5118 MiB/s.
Esta diferencia se puede atribuir a factores como la sobrecarga de llamadas al sistema, la gestión de caché, entre otros cosas.

### Compare sus resultados con los valores de referencia de la tabla de la guía. ¿Su equipo se comportó como un HDD, un SSD SATA o un SSD NVMe?
Comparando los resultados obtenidos con los valores de referencia, el throughput secuencial es mucho mayor que el de un HDD y un SSD SATA, y se acerca al valor esperado para un SSD NVMe (5 GB/s). Por lo tanto, el comportamiento del sistema corresponde al de un SSD NVMe, lo cual es acorde con las características del dispositivo.


### Imagine que debe almacenar una tabla de estudiantes con 1 millón de registros. Con base en lo que midió, ¿preferiría leerla toda de forma secuencial o acceder a registros individuales de forma aleatoria? ¿Por qué?
En este caso, elegiria leer la tabla de forma secuencial. Esto se debe a que el acceso secuencial aprovecha mejor el throughput del disco, permitiendo leer grandes volúmenes de datos de manera más eficiente.


## 3. Análisis y conclusiones

### ¿Cuál patrón de acceso resultó ser más eficiente en la máquina y cuál es la proporción de diferencia (ventaja secuencial)?
El patrón de acceso más eficiente en la máquina fue el acceso secuencial. La mayor diferencia fue en bloques de 16 KB, donde el acceso secuencial fue aproximadamente 1.77 veces más rápido que el acceso aleatorio. En otros tamaños de bloque la diferencia fue menor, llegando a valores cercanos a 1 en bloques grandes como 256 KB.

---

### ¿Cómo influye el tamaño de la unidad de lectura en la mitigación del costo del acceso aleatorio?
El tamaño de bloque influye directamente en el rendimiento del acceso aleatorio. Cuando aumenta el tamaño de la unidad de lectura, el throughput del acceso aleatorio también aumenta significativamente. Esto ocurre porque se transfiere más información en cada operación

---

### ¿En qué puntos su hardware se alejó más del modelo teórico y qué factores físicos (interfaz, temperatura, caché) podrían explicarlo?
El hardware de mi equipo se alejó más del modelo teórico en el acceso secuencial con bloques pequeños (4KB), donde el throughput real fue de aproximadamente 272 MiB/s, muy inferior al valor teórico. Esta diferencia se puede explicar por factores como la sobrecarga de llamadas al sistema, el uso de caché, y variaciones de temperatura, lo cual afecta el rendimiento real.

---

### ¿Por qué, incluso en unidades de estado sólido (SSD) sin componentes mecánicos, el acceso aleatorio sigue siendo más costoso que el secuencial?
El acceso aleatorio sigue siendo más costoso que el secuencial gracias a la latencia asociada a cada operación de lectura. Cada acceso aleatorio implica mas operaciones, lo cual requiere un costo adicional. En cambio, el acceso secuencial permite un flujo mas directo de datos, reduciendo la cantidad de operaciones necesarias.

---

### Si estuviera diseñando un Motor de Base de Datos, ¿de qué manera utilizaría estos hallazgos para optimizar la velocidad de recuperación de registros?
Si yo diseñara un motor de base de datos, priorizaria el acceso secuencial y el uso de bloques grandes. Para de esta manera, aprovechar mejor el throughput del disco y reducir el impacto de la latencia

---
