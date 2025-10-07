# Universidad

Proyecto de ejemplo para gestión universitaria usando ASP.NET Core Razor Pages (.NET 8).

## Características
- Gestión de cursos, estudiantes e inscripciones
- Autenticación con Identity
- Entity Framework Core

## Requisitos
- .NET 8 SDK
- SQL Server (o modificar la cadena de conexión)

## Configuración
1. Clona el repositorio:
   ```bash
   git clone https://github.com/skyneett/UniversityChar.git
   ```
2. Restaura los paquetes:
   ```bash
   dotnet restore
   ```
3. Actualiza la cadena de conexión en `appsettings.json` si es necesario.
4. Aplica las migraciones:
   ```bash
   dotnet ef database update
   ```
5. Ejecuta la aplicación:
   ```bash
   dotnet run --project Universidad/Universidad.csproj
   ```

## Estructura
- `Models/`: Modelos de datos
- `Pages/`: Razor Pages
- `wwwroot/`: Archivos estáticos

---

> Proyecto base para prácticas universitarias.
