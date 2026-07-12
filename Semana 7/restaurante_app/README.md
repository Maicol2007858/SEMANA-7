# Sistema de Restaurante

## Estudiante

Maicol Alexander Castillo Perea

## Descripción

Este proyecto corresponde a la Semana 7 de Programación Orientada a Objetos.

El sistema permite registrar, listar y buscar productos y clientes mediante un menú interactivo desarrollado en Python.

## Estructura del proyecto
restaurante_app/
├── modelos/
│ ├── init.py
│ ├── producto.py
│ └── cliente.py
├── servicios/
│ ├── init.py
│ └── restaurante.py
└── main.py

## Clase Producto

La clase Producto utiliza un constructor tradicional (__init__) para crear los objetos y emplea los decoradores @property y @setter para validar los atributos.

## Clase Cliente

La clase Cliente utiliza el decorador @dataclass para facilitar la creación de objetos.

## Clase Restaurante

Administra las listas de productos y clientes, permitiendo registrar, listar y buscar información.

## Menú

El programa cuenta con un menú interactivo que permite crear objetos mediante datos ingresados por el usuario utilizando input().

## Reflexión

La Programación Orientada a Objetos facilita la organización del código y permite crear sistemas más ordenados, reutilizables y fáciles de mantener mediante el uso de clases y objetos.
