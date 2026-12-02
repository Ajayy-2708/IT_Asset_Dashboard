# IT Asset Dashboard (Power BI)

An interactive Power BI Desktop report (`IT_Asset_Dashboard.pbix`) designed to track enterprise IT hardware assets, device activity status, maintenance expenses, and monthly performance trends.

## Data Model

The Power BI semantic model brings together four core tables:

| Table | Purpose |
| :--- | :--- |
| `Master_Data` | Device inventory metadata (`DeviceID`, `Manufacturer`, `Status`, active/total device measures) |
| `Maintenance_Records` | Device maintenance logs (`MaintenanceType`, `Total Maintenance Cost`) |
| `Performance_Metrics` | Time-series device telemetry (`MetricID`, `Timestamp`, `Status`, `Average Metric`, `Average Performance Metric`) |
| `Usage_Logs` | Historical device usage telemetry |

## Dashboard Features

### Key Performance Indicators (KPI Cards)
- **Total Devices** (`Master_Data.Total Devices`)
- **Active Devices** (`Master_Data.Active Devices`)
- **Total Maintenance Cost** (`Maintenance_Records.Total Maintenance Cost`)
- **Average Performance Metric** (`Performance_Metrics.Average Metric`)

### Visualizations
- **Devices by Manufacturer** — Clustered bar chart comparing device counts across manufacturers.
- **Monthly Average Performance** — Line chart tracking average device performance over monthly timestamps.
- **Device Status Distribution** — Donut chart showing breakdown by device status.
- **Maintenance Cost by Type** — Clustered column chart highlighting maintenance expenditure across maintenance categories.

### Interactive Filters
- **Manufacturer Slicer** (`Master_Data.Manufacturer`)
- **Status Slicer** (`Master_Data.Status`)
- **Clear Filters** action button

## How to Use

1. Download or clone this repository.
2. Open `IT_Asset_Dashboard.pbix` in **Microsoft Power BI Desktop**.
3. Use the **Manufacturer** and **Status** slicers to filter KPIs and charts dynamically, or click the **Clear Filter** button to reset selections.
