# literatura
# 📚 Desafío Libros - Alura

Este proyecto en Java con Spring Boot permite explorar libros de la API pública [Gutendex](https://gutendex.com/), almacenar información en una base de datos, y consultar libros y autores a través de un menú interactivo por consola.

## 🚀 Funcionalidades

A través de un menú en consola, el usuario puede:

1. 🔍 Buscar un libro en la web por título y guardarlo en la base de datos.
2. 📖 Mostrar todos los libros buscados y almacenados.
3. 🧠 Buscar un libro almacenado por su título.
4. 📚 Listar todos los libros registrados.
5. ✍️ Listar todos los autores registrados.
6. 🔥 Mostrar los 10 libros más descargados.
7. 🌍 Buscar libros según su idioma (inglés, español, francés, etc.).
8. 🕰️ Consultar qué autores estaban vivos en un año determinado.
9. 🪦 Mostrar los 5 autores con más años de fallecidos (A.C. y D.C.).
10. 🔎 Buscar un autor por su nombre.

## 💡 Tecnologías usadas

- **Java 17+**
- **Spring Boot 3**
- **JPA/Hibernate**
- **PostgreSQL o H2 (según configuración)**
- **API externa:** [Gutendex](https://gutendex.com/)
- **Librerías y herramientas:** Jackson, Maven, Git




## 🌍 API de libros - Gutendex
La aplicación obtiene información de libros desde:
https://gutendex.com/books/



## 📂 Base de datos
El sistema guarda y gestiona:

1. Libros: título, número de descargas, idiomas
2. Autores: nombre, fecha de nacimiento y fallecimiento
3. Relación muchos a muchos entre libros y autores
4. Relación muchos a muchos entre libros y idiomas







# literatura
