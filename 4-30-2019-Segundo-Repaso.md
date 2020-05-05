# Bitacora

POO

UML


# Apuntes

### POO
Cuando se hace una instancia se reserva memoria para el objeto

Todos los objetos usan los mismos métodos. Es decir los métodos no se copian para cada objeto

En la clase padre se pueden definir métodos privados que no pueden acceder los hijos

Polymorfismo: ejemplo de diferentes animales que pueden hacer lo mismo

Dynamic Binding: Solo una copia del código, las muchas o diferentes instancias de un programa, usan los mismos métodos

Reutilizar objetos:

* herencia

* composición

### Uml
Antiguos metodos de modelar

* Boosch
* OOSE
* OMT

**Modelo Funcional**

Casos de uso
  * Requerimientos y funcionalidades del programa
  * Extend y include: una funcinalidad depende de otra
    * Extend: despues de ejecutarse una, el segundo puede o no ejecutarse
    * Include: cuando termine el primero, el segundo si o si se ejecutan
  * Generalización: Herencia entre casos de uso

**Modelo de objetos**

Diagramas de clase
* Asociación
  * Binaria: entre dos
  * Reflexiva: Con sigo misma
* Dependencia
* Generalización

Diagrama de componentes

Diagrama de deploy
* Todo lo que se ocupa para hacer deploy 

**Modelo Dinámico**

Diagrama de secuencia
* Intercambio de mensajes entre objetos
