# U4S8 — Pesqueira Gamez Manuel Angel

## Cómo correrlo localmente
1. Crear y activar un entorno virtual

2. pip install -r requirements.txt

3. Copiar .env.example a .env y completar con credenciales propias de Aiven

4. python manage.py migrate

5. python manage.py runserver

## Demo en vivo (producción)
https://u4p2-pesqueira-gamez-manuel-angel-rec.onrender.com

## Qué hace este proyecto
Este proyecto es un administrador de servicios, en los cuales
puedes registrar diferentes servicios, con su categoria, titulo,
costo y una descripcion del mismo.

## Stack técnico
Django + MySQL (Aiven) + Tailwind CSS + Render

## Cómo se prueba el aislamiento por usuario
Se creo un aislamiento de los servicios por medio de el usuario logueado, con esto cada usuario puede eliminar, ediatr o crear sus propios servicios sin poder hacer tales acciones para los servicios de otros usuarios.

## Historial de unidades
- Unidad 1: portafolio estático con HTML5 + Tailwind

- Unidad 2: modelo Servicio migrado a MySQL, deploy dinámico en Render

- Unidad 3: CRUD completo con ModelForms + autenticación y sesiones

- Unidad 4: paginación, búsqueda, UI review y defensa final