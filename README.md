# GestionVeterinaria

GestionVeterinaria es una API REST desarrollada con .NET 9 y ASP.NET Core para administrar la información de una clínica veterinaria.

Permite gestionar dueños, mascotas, veterinarios, especialidades, historiales médicos, vacunas, tratamientos y servicios médicos mediante operaciones CRUD (crear, consultar, modificar y eliminar).

> Proyecto desarrollado para la materia de Bases de Datos Avanzadas.

## Tecnologías utilizadas

- **Lenguaje:** C#
- **Framework:** .NET 9, ASP.NET Core
- **Base de datos:** LiteDB
- **Documentación:** Swagger UI
- **Arquitectura:** por capas (controladores, servicios, DTO, modelos y acceso a datos)

## Arquitectura del proyecto

```text
GestionVeterinaria
├── Controllers
├── Data
│   ├── LiteDbContext.cs
│   └── Models
├── Dtos
├── Services
│   ├── Implementations
│   └── Interfaces
└── Program.cs
```

- **Controllers:** reciben las peticiones HTTP y devuelven las respuestas.
- **Services:** contienen la lógica de negocio (interfaces e implementaciones).
- **Dtos:** definen los datos que entran y salen de la API.
- **Data:** modelos y acceso a la base de datos LiteDB.

## Funcionamiento general

1. El cliente envía una petición HTTP a un endpoint.
2. El controlador valida los datos recibidos (DTO).
3. El servicio aplica la lógica de negocio.
4. La capa de datos consulta o modifica la base de datos LiteDB.
5. La API devuelve la respuesta en formato JSON.

## Endpoints principales

| Recurso | Operaciones |
| --- | --- |
| `/api/duenos` | Crear, consultar, modificar y eliminar dueños |
| `/api/mascotas` | Crear, consultar, modificar y eliminar mascotas |
| `/api/veterinarios` | Gestionar veterinarios |
| `/api/especialidades` | Gestionar especialidades |
| `/api/historiales` | Gestionar historiales médicos |
| `/api/vacunas` | Gestionar vacunas |
| `/api/tratamientos` | Gestionar tratamientos |
| `/api/servicios` | Gestionar servicios médicos |

La lista completa y probable de cada endpoint está disponible en Swagger UI al ejecutar el proyecto.

## Ejemplo de uso

**Petición:** `POST /api/mascotas`

```json
{
  "nombre": "Luna",
  "especie": "Perro",
  "raza": "Labrador",
  "edad": 3,
  "duenoId": 1
}
```

**Respuesta:** `201 Created`

```json
{
  "id": 1,
  "nombre": "Luna",
  "especie": "Perro",
  "raza": "Labrador",
  "edad": 3,
  "duenoId": 1
}
```

## Requisitos previos

- [.NET 9 SDK](https://dotnet.microsoft.com/download)

## Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Marichat31/GestionVeterinaria.git
   cd GestionVeterinaria
   ```

2. Restaura las dependencias:

   ```bash
   dotnet restore
   ```

3. Ejecuta el proyecto:

   ```bash
   dotnet run
   ```

4. Abre Swagger UI en el navegador para probar los endpoints:

   ```text
   https://localhost:PUERTO/swagger
   ```

   Reemplaza `PUERTO` por el que aparezca en la consola al ejecutar.

La base de datos LiteDB se crea automáticamente al iniciar la aplicación.

## Autora

**Maria Juarez Matias**
[LinkedIn](https://www.linkedin.com/in/maria-juárez-matías-744219426) · matiasmaria932004@gmail.com
