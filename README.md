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

## Modelo de datos

```mermaid
erDiagram
    Users ||--o{ BankAccounts : tiene
    AccountType ||--o{ BankAccounts : clasifica
    Users ||--o{ Orders : realiza
    Payments ||--o{ Orders : paga
    PaymentMethodsTypes ||--o{ Payments : "medio de"
    PaymentStates ||--o{ Payments : "estado de"
    Users ||--o{ Products : publica
    ProductCategories ||--o{ Products : agrupa
    ProductsStates ||--o{ Products : "estado de"
    Suppliers ||--o{ Products : suministra
    TransactionTypes ||--o{ Products : "tipo de"
    Products ||--o{ Comments : recibe
    Products ||--o{ OrderDetails : "aparece en"
    SuppliersStates ||--o{ Suppliers : "estado de"
    TransactionTypes ||--o{ Transactions : clasifica
    Permissions ||--o{ Users : "rol de"
    UserStates ||--o{ Users : "estado de"
    Permissions ||--o{ UserXPermission : asigna
    UserStates ||--o{ UserXPermission : "ver nota"
```

**Pendiente de corregir:** `UserXPermission.UserId` está relacionado con `UserStates` en lugar de `Users`.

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
