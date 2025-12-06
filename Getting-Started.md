# Tools to install

- Visual Studio 2022 - https://visualstudio.microsoft.com/vs/community/
- SQL Server Management Studio (SSMS) - https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16
- LocalDB 2022 - https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/sql-server-express-localdb?view=sql-server-ver16

# Setting up the IDE (recommendations)

- Enable the `Package Manager Console` window by going to `Tools > NuGet Package Manager > Package Manager Console`. This adds a console for the package manager to the bottom window where the build output shows. This is useful for running EF Core commands and installing dependencies (although you can do that through the UI as well)
- Enable the `SQL Server Object Explorer` window by going to `View > SQL Server Object Explorer`. This will reveal a new window panel for inspecting your local DBs. This is handy to view or edit data in your local DB while inside of Visual Studio. (It's like an inlined version of the SSMS.)

# Seeding the database

Unzip the [BOUNTY.zip](https://github.com/N-E-W-E-R-T-H/SKELETON-KING/blob/main/BOUNTY.zip) to get `BOUNTY.bak`. Use this file in the following steps to restore the database.

NOTE: All passwords for the seeded users are set to the string `test`. For instance `devourer////test`.

1. Run the Microsoft SQL Server Management Studio
2. Connect to server type `Database Engine` with string `(LocalDB)\MSSQLLocalDB`. And use authentication method `Windows Authentication`.
3. Right click on the `Databases` folder in the left-hand panel and select `Restore Database`
4. In the wizard, select the Source -> `Device`. Click the 3-dot menu to select the "Backup media". And click `Add` to find the `.bak` file.
  - This should now show the `BOUNTY` database
  - Press "okay" to start the restoration
5. You should now see the `BOUNTY` database listed under the `Databases` folder on the left-hand panel.