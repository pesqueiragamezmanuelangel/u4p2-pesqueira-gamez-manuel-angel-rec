<!-- título del repo: cambia por tus nombres reales -->
# U4S8 — Pesqueira Gamez Manuel Angel

<!-- sección con los pasos para correr el proyecto en otra computadora -->
## Cómo correrlo localmente
<!-- paso 1: el entorno virtual -->
1. Crear y activar un entorno virtual
<!-- paso 2: instalar los paquetes de requirements.txt -->
2. pip install -r requirements.txt
<!-- paso 3: crear el .env a partir del ejemplo -->
3. Copiar .env.example a .env y completar con credenciales propias de Aiven
<!-- paso 4: crear las tablas en MySQL -->
4. python manage.py migrate
<!-- paso 5: arrancar el servidor -->
5. python manage.py runserver

<!-- sección con la URL pública de Render -->
## Demo en vivo (producción)
<!-- tu dirección real de Render de esta práctica -->
https://u4p2-pesqueira-gamez-manuel-angel-rec.onrender.com

<!-- sección que explica el proyecto a quien lo visite -->
## Qué hace este proyecto
<!-- reemplaza el texto entre corchetes por tu descripción -->
Este proyecto es un administrador de servicios, en los cuales
puedes registrar diferentes servicios, con su categoria, titulo,
costo y una descripcion del mismo.

<!-- sección con las tecnologías usadas -->
## Stack técnico
<!-- las 4 herramientas del curso -->
Django + MySQL (Aiven) + Tailwind CSS + Render

<!-- sección con la prueba de seguridad de la Semana 6 -->
## Cómo se prueba el aislamiento por usuario
<!-- pega aquí la explicación que escribiste en el README de la Semana 6 -->
Se creo un aislamiento de los servicios por medio de el usuario logueado, con esto cada usuario puede eliminar, ediatr o crear sus propios servicios sin poder hacer tales acciones para los servicios de otros usuarios.

<!-- sección con el recorrido del curso -->
## Historial de unidades
<!-- Unidad 1 -->
- Unidad 1: portafolio estático con HTML5 + Tailwind
<!-- Unidad 2 -->
- Unidad 2: modelo Servicio migrado a MySQL, deploy dinámico en Render
<!-- Unidad 3 -->
- Unidad 3: CRUD completo con ModelForms + autenticación y sesiones
<!-- Unidad 4 -->
- Unidad 4: paginación, búsqueda, UI review y defensa final