# API bancaria en .NET

API REST desarrollada como proyecto académico en equipo para gestionar usuarios y permisos, bancos, cuentas, productos, proveedores, pedidos, pagos y transacciones.

**Estado:** proyecto académico de 2024, sin mantenimiento activo.

## Tecnologías

- C# y .NET 8 (ASP.NET Core Web API)
- Entity Framework Core 8 con SQL Server
- Swagger para explorar los endpoints

## Organización del código

`Controllers` → `Services` → `Repositories` → `Context` (Entity Framework) → SQL Server

Las entidades están en `Models` y los cambios de la base de datos en `Migrations`.

## Mi aporte

Nicolás Rico: modelos de entidades, relaciones con llaves foráneas y configuración del contexto de base de datos (octubre de 2024). Se puede verificar en el historial de commits.

## Equipo

Santiago Aroca, Zamir Alejandro Aroca Fuentes y Nicolás Rico. Esta es una copia publicada con autorización, sin los datos de conexión originales.

## Cómo ejecutarlo

Requisitos: SDK de .NET 8 y una instancia de SQL Server.

1. En `BacklEndProyecto/appsettings.json`, reemplaza los valores `REEMPLAZAR` por los de tu base de datos. No subas tus claves.
2. Crea la base de datos:

   ```bash
   dotnet tool install --global dotnet-ef --version 8.0.10
   dotnet ef database update --project BacklEndProyecto
   ```

3. Inicia la API con `dotnet run --project BacklEndProyecto` y abre `/swagger` en la dirección que muestre la consola.

## Limitaciones conocidas

- No tiene autenticación: cualquiera que llegue a la API puede usar los endpoints.
- CORS está abierto a cualquier origen.
