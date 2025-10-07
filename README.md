# BaseDeDatosTest1
# 📚 Sistema de Gestión Bibliotecaria - Base de Datos

Este proyecto contiene el diseño de una base de datos relacional para la gestión de una biblioteca. El sistema permite administrar libros, autores, editoriales, usuarios, reservas y préstamos de copias físicas.

## 🧱 Estructura de la Base de Datos

La base de datos está compuesta por las siguientes entidades:

### 1. `libro`
Contiene información bibliográfica de cada libro.
- `id_libro`: Identificador único
- `titulo_libro`: Título del libro
- `isbn_libro`: Código ISBN
- `num_pag`: Número de páginas
- `fecha_publicacion_libro`: Fecha de publicación
- `id_editorial_libro`: FK a `editorial`
- `portada`: Imagen de la portada

### 2. `editorial`
Información sobre las editoriales.
- `id_editorial`: Identificador único
- `nombre_editorial`: Nombre completo
- `nombre_abreviado_editorial`: Nombre corto
- `sitio_web_editorial`: URL del sitio web

### 3. `autor`
Datos personales y profesionales de los autores.
- `id_autor`: Identificador único
- `nombre_autor`, `apellido_autor`: Nombre completo
- `nombre_abreviado_autor`: Nombre corto
- `fecha_nacimiento_autor`, `fecha_fallecimiento_autor`: Fechas relevantes
- `sitio_web_autor`: URL personal o profesional

### 4. `autor_libro`
Tabla intermedia para la relación N:N entre autores y libros.
- `id_autor_libro`: Identificador único
- `id_autor`: FK a `autor`
- `id_libro`: FK a `libro`

### 5. `usuario`
Información básica de los usuarios registrados.
- `id_usuario`: Identificador único
- `nombre_usuario`, `apellido_usuario`: Nombre completo
- `correo_usuario`, `telefono_usuario`, `direccion_usuario`: Datos de contacto
- `imagen_usuario`: Foto de perfil

### 6. `usuario_login`
Datos de autenticación y firma digital.
- `id_usuario_login`: Identificador único
- `id_usuario`: FK a `usuario`
- `nombre_login`, `contrasena_login`: Credenciales
- `firma_digital_login`, `imagen_digital_login`: Seguridad avanzada

### 7. `reserva`
Registra reservas de copias físicas.
- `id_reserva`: Identificador único
- `fecha_reserva`, `fecha_inicio_reserva`, `fecha_fin_reserva`: Fechas clave
- `id_usuario_reserva`: FK a `usuario`
- `id_copia_fisica`: FK a `copia_fisica`

### 8. `copia_fisica`
Cada ejemplar físico de un libro.
- `id_copia_fisica`: Identificador único
- `codigo_copia_fisica`: Código interno
- `estado_copia_fisica`: Disponible, prestado, reservado, etc.
- `id_libro`: FK a `libro`

### 9. `prestamo`
Historial de préstamos realizados.
- `id_prestamo`: Identificador único
- `fecha_inicio_prestamo`, `fecha_fin_prestamo`, `fecha_devolucion_prestamo`: Fechas clave
- `id_usuario_prestamo`: FK a `usuario`
- `id_copia_fisica`: FK a `copia_fisica`

## 🔗 Relaciones Clave

- Un **libro** puede tener múltiples **autores** y viceversa (`autor_libro`)
- Un **libro** pertenece a una **editorial**
- Un **usuario** puede tener múltiples **reservas** y **préstamos**
- Cada **copia física** está asociada a un **libro**
- Las **reservas** y **préstamos** se hacen sobre **copias físicas**

## 🛠️ Tecnologías Recomendadas

- PostgreSQL o MySQL para el motor de base de datos
- ORMs sugeridos: Sequelize, Hibernate, Prisma
- Frontend: React, Angular o Vue
- Backend: Node.js, Java Spring Boot, Python Flask

## 📌 Consideraciones

- Las imágenes deben almacenarse como blobs o rutas en el sistema de archivos.
- Las contraseñas deben cifrarse antes de almacenarse.
- Se recomienda normalización hasta 3FN para evitar redundancias.

## 📄 Licencia

Este proyecto es de uso académico y puede adaptarse para fines educativos o institucionales.

---


