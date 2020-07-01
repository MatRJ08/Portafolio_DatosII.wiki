Tipos de discos duros

IDE: tenían integrada la tecnología ATA(después cambia a PATA)

SCSI standard para conectar una computadora con un dispositivo

SIS (versión actual del SCSI)

**Arrays de Discos**

Técnicas
* Data Striping
  * Dividir un data secuencial lógicamente(como un archivo)

* Mirroring
  * Backups 

**Bit de paridad/Bit de checkeo**

Un bit que se agrega al final de una cadena de bits para saber si la cantidad de bits en la cadena es par o impar

Forma sencilla de detectar errores en una cadena (No es la más eficiente)

Numero de paridad par: Se pone un uno si la cantidad de unos es impar

Numero de paridad impar: Se pone un uno si la cantidad de unos es par

**Raid 0**

No tiene tolerancia a fallos

Divide la info en varios discos

Acceso paralelo
* Posiblemente dure menos leyendo/escribiendo un archivo

Mínimo 2 discos

**Raid 1**

Mirroring 

No tiene bit de paridad

No hace striping

Escritura más lenta al hacerse en varios discos a la vez

Al menos dos discos

Redundancia
* Gran tolerancia a fallos

**Raid 2**

No usado comúnmente

SI existen implementaciones

Striping a nivel de bit

Discos giran sincrónica


**Raid 3**

Byte striping

Paridad dedicada 

Discos giran de forma sincrónica

**Raid 4**

Strinping de bloque

Paridad dedicada

La info de paridad se almacena en uj solo disco

Archivos distribuidos

Los discos operan de forma independiente

I/O de forma paralela

**Raid 5**

Striping de bloque

Paridad distribuida

La info de paridad se distribuye entre todos los discos

Tolerancia a fallos(pueden hasta fallar 2)

Al menos 2 discos

Buen rendimiento y buena redundancia

Lecturas rápidas, pero escrituras lentas (por calcular y escribir la paridad al escribir)

Espacio total = (numero de dispositivos - 1) * tamaño del disco más pequeño
> El -1 se debe a los espacios que ocupa la paridad

El momento en el que falle un disco, baja el rendimiento. Porque repone la info del disco perdido

Usa la técnica del XOR para reponer la info perdida

**Raid 6**

Striping de bloque

Doble paridad

**Raid 10**

Raid 1 + 0

Mirroring y striping

Data en stripes entre todos los discos

Discos primarios hacen mirroring en los secundarios

Mínimo 4 discos

Excelente redundancia y rendimiento

Mejor opcion para aplicaciones criticas
