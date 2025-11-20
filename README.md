# YAR Project — Data Dictionary

## 1. Sampling Sites

| Site ID | Site Name | Description | Coordinates |
|--------|-----------|-------------|-------------|
| `P01` | Upstream 1 | Upstream reference site located before any wastewater influence. | *(add lat/lon)* |
| `P02` | Upstream 2 | Upstream site hydrologically independent from wastewater plumes. | *(add lat/lon)* |
| `P03` | Hospital Effluent | Direct discharge point of Hospital Amazónico wastewater into the lagoon. | *(add lat/lon)* |
| `P04` | Effluent–Community Connection | Mixing zone of hospital effluent and community wastewater. | *(add lat/lon)* |
| `P05` | Malecón Yarinacocha | Urban shoreline site influenced by community wastewater. | *(add lat/lon)* |
| `P06` | San José Beach | Recreational site used by local residents. | *(add lat/lon)* |
| `P07` | San Juan Beach | Community recreational area. | *(add lat/lon)* |
| `P08` | San Francisco Port (Downstream) | Downstream site located at Native Community San Francisco. | *(add lat/lon)* |

---

## 1.1 Sampling Events

Sampling events carried out during the 2025 field campaign.

| Event ID | Sampling Date |
|----------|----------------|
| `YARE01` | May 19, 2025 |
| `YARE02` | June 10, 2025 |
| `YARE03` | July 1, 2025 |
| `YARE04` | July 22, 2025 |
| `YARE05` | August 12, 2025 |
| `YARE06` | September 2, 2025 |

---

## 2. Environmental Variables

Environmental covariates extracted from satellite datasets (ERA5-Land) for each sampling site and date.

---

### 2.1 Hydrological Variables

| Variable | Description | Units |
|----------|-------------|--------|
| `precipitation` | Total precipitation for the day. | mm/day |
| `runoff_max` | Maximum surface runoff of the day. | kg·m⁻²·s⁻¹ |
| `runoff_min` | Minimum surface runoff of the day. | kg·m⁻²·s⁻¹ |

---

### 2.2 Climatic Variables

| Variable | Description | Units |
|----------|-------------|--------|
| `land_surface_temperature` | Land surface temperature. | °C |
| `temperature_2m` | Air temperature measured at 2 meters above the surface. | °C |
| `wind_speed_horizontal_max` | Maximum horizontal wind speed. | m/s |
| `wind_speed_horizontal_min` | Minimum horizontal wind speed. | m/s |
| `wind_speed_vertical_max` | Maximum vertical wind speed. | m/s |
| `wind_speed_vertical_min` | Minimum vertical wind speed. | m/s |

