# Practical 9 - Placement Dashboard

**Student:** Vansh Lalwani  
**Enrollment No.:** 92410103154  
**Subject:** 01CE1523 - .NET Technologies  
**Experiment 9:** Develop Placement Dashboard using Data Controls and an Alternative to Crystal Reports.

## Technology
- ASP.NET Core MVC (.NET 8)
- ADO.NET with Microsoft.Data.SqlClient
- SQL Server / LocalDB
- Bootstrap 5.3

## Project structure
All source files are available in the `PlacementDashboard/` folder:
- `1_Database/` - database creation, table/sample data, and report queries
- `2_Connection/` - SQL connection helper and connection-string examples
- `3_Dashboard/Models/` - placement, company, view-model, and status classes
- `3_Dashboard/PlacementRepository.cs` - database queries and dashboard data access
- `Controllers/` - dashboard and printable-report actions
- `Views/` - dashboard, printable report, and error pages
- `wwwroot/css/site.css` - dashboard styling
- `appsettings.json`, `Program.cs`, and `PlacementDashboard.csproj` - application configuration and startup

## Run locally
1. Install the .NET 8 SDK and SQL Server LocalDB (or use a SQL Server instance).
2. Run `PlacementDashboard/1_Database/01_CreateDatabase.sql`, followed by the remaining SQL scripts in that folder in order.
3. Check `PlacementDashboard/appsettings.json` and adjust `ConnectionStrings:DefaultConnection` for your database instance.
4. From the `PlacementDashboard/` folder, run:
   ```bash
   dotnet restore
   dotnet run
   ```
5. Open the local URL printed by ASP.NET Core. Use the Dashboard filters to view placement statuses and **Open Printable Report / Save as PDF** to generate the report.

## Notes
- The database seed records are demonstration data from the practical.
- `2_Connection/ConnectionStrings.txt` contains connection-string examples. Replace machine-specific values with settings for your environment before running.
- This repository publishes the source code; running the MVC application requires a .NET 8 host and a reachable SQL Server database.
