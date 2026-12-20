# Agenda telefónica (Estructura de Datos – UEA)

Programa de consola en Python correspondiente a la **Guía de Prácticas #01** de Estructura de Datos (UEA-L-UFB-032): sistema **A. Agenda telefónica**.

## Requisitos
- Python 3.8 o superior (probado con Python 3.12). No requiere librerías externas.

## Cómo ejecutarlo
1. Descargue o clone el repositorio.
2. Abra una terminal en la carpeta del proyecto.
3. Ejecute:
   ```
   python agenda_telefonica.py
   ```
   (en algunos sistemas: `python3 agenda_telefonica.py`)

## Menú
1. Registrar contacto
2. Visualizar contactos
3. Consultar por un criterio (categoría o nombre)
4. Mostrar reporte de resumen (matriz categoría × favorito, edad promedio, % de favoritos)
5. Salir

## Estructuras utilizadas
- **Registro:** clase `Contacto` con atributos privados y propiedades de solo lectura.
- **Vector:** lista de tamaño fijo (50 posiciones) dentro de la clase `Agenda`.
- **Matriz:** lista de listas 3×2 (categoría × condición de favorito).
- **Tipos de datos:** `str`, `int`, `float`, `bool` y carácter (cadena de longitud 1) con conversiones `int()` y `float()`.

## Autor
NATALIA BELÉN CARVAJAL DÍAZ – Universidad Estatal Amazónica, 2026.