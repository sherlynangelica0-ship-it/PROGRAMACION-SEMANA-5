# Sistema básico de gestión de restaurante

**Estudiante:** Sherlyn Angelica Vargas Tapuy
**Asignatura:** Programación Orientada a Objetos
**Semana:** 5

## Descripción del sistema

Este proyecto presenta un sistema básico de gestión de restaurante desarrollado en Python aplicando los principios de la Programación Orientada a Objetos (POO). El sistema permite registrar productos disponibles en el restaurante y clientes, almacenando la información en listas administradas por la clase **Restaurante**.

El objetivo principal es demostrar la aplicación de conceptos fundamentales de la POO, como el uso de clases, objetos, constructores, atributos, métodos, el método especial `__str__()`, importaciones entre módulos y la organización del código en diferentes archivos.

## Estructura del proyecto

```text
restaurante_app/
│
├── modelos/
│   ├── producto.py
│   └── cliente.py
│
├── servicios/
│   └── restaurante.py
│
├── main.py
│
└── README.md
```

## Explicación de los archivos

**modelos/producto.py**
Contiene la clase **Producto**, que representa un plato, bebida o cualquier producto disponible en el restaurante. Incluye atributos como código, nombre, precio y disponibilidad.

**modelos/cliente.py**
Contiene la clase **Cliente**, encargada de representar a una persona registrada en el sistema mediante datos como cédula, nombre y teléfono.

**servicios/restaurante.py**
Contiene la clase **Restaurante**, responsable de administrar las listas de productos y clientes registrados, además de los métodos para agregarlos y mostrarlos.

**main.py**
Es el archivo principal del proyecto. En él se crean los objetos de las diferentes clases, se registran productos y clientes y se ejecutan los métodos para comprobar el funcionamiento del sistema.

## Conceptos aplicados

* Uso de clases y objetos.
* Constructores (`__init__()`).
* Atributos y métodos.
* Método especial `__str__()`.
* Importaciones entre archivos.
* Uso de listas como tipo de dato compuesto.
* Tipos de datos básicos (`int`, `str`, `float` y `bool`).
* Identificadores descriptivos y buenas prácticas de programación.
* Organización modular del proyecto.

## Cómo ejecutar el programa

1. Abrir la carpeta del proyecto en Visual Studio Code.
2. Acceder a la carpeta **restaurante_app**.
3. Abrir la terminal integrada.
4. Ejecutar el archivo principal con el siguiente comando:

```bash
python main.py
```

## Reflexión

La organización modular facilita el desarrollo y mantenimiento del software, ya que permite separar las responsabilidades de cada componente del sistema. En este proyecto, cada clase cumple una función específica: **Producto** y **Cliente** representan las entidades principales, mientras que **Restaurante** administra la información y las operaciones del sistema. Esta estructura hace que el código sea más ordenado, reutilizable y fácil de comprender, además de favorecer futuras ampliaciones del proyecto.
