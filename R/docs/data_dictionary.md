# YAR Project — Data Dictionary

## 1. Sampling Sites

| Site ID | Site Name | Description | Coordinates |
|--------|-----------|-------------|-------------|
| `P01` | Upstream 1 | Upstream reference site located before any wastewater influence. | *(add lat/lon)* |
| `P02` | Upstream 2 | Upstream site hydrologically independent from wastewater plumes. | *(add lat/lon)* |
| `P03` | Hospital Effluent | Direct discharge point of Hospital Amazónico wastewater into the lagoon. | *(add lat/lon)* |
| `P04` | Effluent–Community Connection | Mixing zone of hospital effluent and community wastewater. | *(add lat/lon)* |
| `P05` | Malecon Yarinacocha | Urban shoreline site influenced by community wastewater. | *(add lat/lon)* |
| `P06` | San José Beach | Recreational site used by local residents. | *(add lat/lon)* |
| `P07` | San Juan Beach | Community recreational area. | *(add lat/lon)* |
| `P08` | San Francisco Port (Downstream) | Downstream site located at Native Community San Francisco. | *(add lat/lon)* |



---

## 2. Environmental Variables

Environmental covariates extracted from satellite datasets (ERA5-Land) for each sampling site and date.

---

### **2.1 Hydrological Variables**

| Variable | Description | Units |
|----------|-------------|--------|
| `precipitation` | Total precipitation for the day. | mm/day |
| `runoff_max` | Maximum surface runoff of the day. | kg·m⁻²·s⁻¹ |
| `runoff_min` | Minimum surface runoff of the day. | kg·m⁻²·s⁻¹ |

---

### **2.2 Climatic Variables**

| Variable | Description | Units |
|----------|-------------|--------|
| `land_surface_temperature` | Land surface temperature. | °C |
| `temperature_2m` | Air temperature measured at 2 meters above surface. | °C |
| `wind_speed_horizontal_max` | Maximum horizontal wind speed. | m/s |
| `wind_speed_horizontal_min` | Minimum horizontal wind speed. | m/s |
| `wind_speed_vertical_max` | Maximum vertical wind speed. | m/s |
| `wind_speed_vertical_min` | Minimum vertical wind speed. | m/s |
