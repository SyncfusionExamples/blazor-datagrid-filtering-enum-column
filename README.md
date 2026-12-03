# Blazor DataGrid - Filtering Enum Column

## Overview

This sample demonstrates how to filter an ENUM-type column in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) using a [DropDownList](https://www.syncfusion.com/blazor-components/blazor-dropdown-list) component. Instead of using the default filter input, the sample provides a dropdown-based filtering interface that displays the available enum values and allows users to quickly filter records based on the selected enum option. This approach improves usability when filtering fields that are backed by strongly typed enumerations and helps ensure consistent filter values.

## Key Features

- Demonstrates filtering of ENUM-type data within the Syncfusion Blazor DataGrid.
- Uses a DropDownList component as a custom filtering interface for enum fields.
- Replaces the standard filter input with a predefined list of enum values.
- Provides a user-friendly filtering experience by restricting filter selections to valid enum members.
- Demonstrates custom filter UI integration within the DataGrid filtering framework.
- Shows how enum values can be displayed and selected through a dropdown control during filtering operations.
- Uses DataGrid filtering functionality while maintaining type-safe enum value selection.
- Serves as a reference implementation for developers who need customized filtering for enum-based columns.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Clone or download this repository.
* Open the project (`Grid-EnumColumnFilter.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Grid-EnumColumnFilter.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project Structure

* `Components/Pages/` — contains the Blazor page (`DataGridFeatures.razor`) that hosts the Syncfusion DataGrid and enum filter implementation.
* `Components/Layout/` — contains the shared layout and navigation components.
* `wwwroot/` — contains static assets required by the sample.
* `Program.cs` — registers Syncfusion Blazor services and configures application startup.

## References

**Documentation**:

* https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started-with-server-app
* https://help.syncfusion.com/grid-sdk/blazor/data-grid/filtering#filter-enum-column

**Live example**:

* https://blazor.syncfusion.com/demos/datagrid/filtering?theme=fluent2

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see https://help.syncfusion.com/grid-sdk/blazor/data-grid/filtering#filter-enum-column

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
