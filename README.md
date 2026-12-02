# DriveDesk — Vehicle Rental Management System

ASP.NET Core 8 Razor Pages web application using C#.

## Features
- Dashboard summary (fleet size, availability, active rentals, rental value)
- Vehicle fleet with Cars, Bikes and Trucks
- Add vehicles to the fleet
- Rent available vehicles and calculate rental costs
- Return vehicles
- Rental activity history
- Responsive browser UI

## OOP concepts demonstrated
1. **Classes and objects:** `Vehicle`, `Car`, `Bike`, `Truck`, `RentalRecord`.
2. **Inheritance:** `Car`, `Bike`, and `Truck` inherit from abstract `Vehicle`.
3. **Polymorphism:** each subtype overrides `GetDescription()`, called through `Vehicle` references.
4. **Interface:** `IRentable` defines `CalculateRentalCost`, `Rent`, and `Return`; `Vehicle` implements it.
5. **Collections:** `List<Vehicle>` and `List<RentalRecord>` store fleet and rental history.

## Run in a browser-based GitHub Codespace
1. Create a GitHub account if needed.
2. Create a new repository and upload the contents of this ZIP.
3. Open the repository, select **Code → Codespaces → Create codespace**.
4. In the Codespaces terminal run:
   ```bash
   dotnet restore
   dotnet run --urls http://0.0.0.0:5000
   ```
5. Open the forwarded port 5000 in the browser.

You do not need to install Visual Studio or VS Code on your computer. Codespaces runs the .NET SDK in the cloud. GitHub documents .NET setup for Codespaces at https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/setting-up-your-dotnet-project-for-codespaces

## Important
This teaching/demo version stores data in memory. Added vehicles and rentals reset when the app restarts. It does not yet include authentication or a database.
