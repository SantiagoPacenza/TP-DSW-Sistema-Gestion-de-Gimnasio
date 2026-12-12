# Propuesta TP DSW

## Grupo

### Integrantes

- 42212 - Rodríguez, Germán
- 51413 - Pacenza, Santiago
- 52889 - Cisneros, Juan Pablo

### Repositorios

- [Repositorio de frontend en GitHub](https://github.com/german-a-rodriguez/TP-DSW-Frontend)
- [Repositorio de backend en GitHub](https://github.com/SantiagoPacenza/TP-DSW-Backend)

### Sistema desplegado

- [Front desplegado con Vercel](https://dswtpfrontend.vercel.app)
- [Backend desplegado con Render](https://tp-dsw-backend-h9vm.onrender.com)
- [Backend desplegado con Render: Health check](https://tp-dsw-backend-h9vm.onrender.com/health)
- [Base de datos MySQL desplegada con TiDB Cloud]

- Observación importante: la primera vez que el front se comunique con el backend, el sistema tardará entre 30 y 50 segundos en responder dado que Render (servicio que aloja el backend) mantiene el backend inactivo por estar utilizando una cuenta free.

### Documentación y video

- [Documentación - Datos de prueba](https://drive.google.com/file/d/1Ycs9ofzNDmRh52Fe36v80xkU0q9HA7rI/view)
- [Video de muestra](https://drive.google.com/file/d/1XX4gar0GBjwfnPZdXFgV6l1ROde9tppk/view?t=0)

## Tema

Sistema de Gestión de gimnasio

### Descripción

_Aplicación web para la gestión de un gimnasio, que permitirá administrar planes de membresía, socios, entrenadores y rutinas personalizadas en base a una solicitud, así como la inscripción a clases de distintas disciplinas._

### Modelo

![Diagrama ER](images/DER_gimnasio.png)

## Alcance Funcional

### Alcance Mínimo

Regularidad:
|Req|Detalle|
|:-|:-|
|CRUD simple|1. CRUD Usuario<br>2. CRUD Plan<br>3. CRUD Disciplina|
|CRUD dependiente|1. CRUD Membresía {depende de} CRUD Plan y CRUD Usuario(cliente)<br>2. CRUD Clase {depende de} CRUD Disciplina y CRUD Usuario(entrenador)|
|Listado<br>+<br>detalle| 1. Listado de solicitud de rutina de clientes filtrado por estado, muestra nombre del cliente, objetivo, fecha de solicitud y estado => detalle CRUD Solicitud<br>2. Listado de clases filtrado por disciplina, muestra día, horario, nombre del entrenador y disponibilidad => detalle CRUD Clase|
|CUU/Epic|1. Solicitar una rutina personalizada<br>2. Crear y asignar una rutina a un cliente|

Adicionales para Aprobación
|Req|Detalle|
|:-|:-|
|CRUD |1. CRUD Usuario<br>2. CRUD Plan<br>3. CRUD Membresía<br>4. CRUD Pago<br>5. CRUD Disciplina<br>6. CRUD Clase<br>7. CRUD Inscripción<br>8. CRUD Solicitud<br>9. CRUD Categoría<br>10. CRUD Ejercicio<br>11. CRUD EjercicioRutina<br> 12. CRUD Rutina|
|CUU/Epic|1. Solicitar una rutina personalizada<br>2. Crear y asignar una rutina a un cliente<br>3. Consultar rutina|

### Alcance Adicional Voluntario

| Req      | Detalle |
| :------- | :------ |
| Listados | 1. Listado de usuarios filtrado por rol, muestra id, rol, nombre, apellido, nombre de usuario, fecha nacimiento, (telefono), cantidad de cuotas que adeuda o estado final de la membresía.<br>2. Listado de ejercicios filtrados por categoría de ejercicios, muestra id, nombre, categoría y descripción.|
| CUU/Epic | 1. Creación de clases de una disciplina para ser dictadas en el gimnasio.<br>2. Inscripción a una clase de una disciplina.|
| Otros    | 1. Log de errores diferenciado por backend y frontend. Se registran tanto en base de datos como en archivo físico.|
