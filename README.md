# Practical 9 – Placement Dashboard

**Student:** Vansh Lalwani  
**Enrollment No.:** 92410103154  
**Subject:** 01CE1523 – .NET Technologies  
**Experiment 9:** Develop Placement Dashboard using Data Controls and an Alternative to Crystal Reports.

## Project bundle
The complete extracted project source is available in [Practical9_Source_Code.zip](./Practical9_Source_Code.zip). It includes the ASP.NET Core MVC application, SQL database scripts, C# models and repository, controller, Razor views, configuration, CSS, and setup notes.

## Run locally
1. Install the .NET 8 SDK and SQL Server LocalDB (or use a SQL Server instance).
2. Run the SQL scripts in the `PlacementDashboard/1_Database/` directory in order.
3. Check `PlacementDashboard/appsettings.json` and adjust `ConnectionStrings:DefaultConnection` for your database instance.
4. From the `PlacementDashboard` folder, run:
   ```bash
   dotnet restore
   dotnet run
   ```
5. Open the local URL printed by ASP.NET Core. Use the Dashboard filters to view placement statuses and **Open Printable Report / Save as PDF** to generate the report.

## Notes
The database seed records are sample data from the practical. Replace connection-string placeholders with settings for your machine before running the app.
