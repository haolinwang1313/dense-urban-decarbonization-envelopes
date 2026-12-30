# Data Sources and Licenses

The [MIT License](../LICENSE) covers the code, the documentation, the Supplementary Information, the technology and scenario inputs and the result tables. It does not cover the tables listed here, which keep the licenses of their sources.

| Files in `data/xinwu_public/` | Source | License |
| --- | --- | --- |
| `nodes.csv`, `network_edges_spatial_proxy.csv`, `node_hour_demand.csv`, `grid_interface_by_node.csv`, `pv_potential_by_node.csv`, `wind_potential_by_node.csv` | Computed in this project for 100 planning nodes. The nodes group the cells of a 250 m grid within the OpenStreetMap boundary of Xinwu District, Wuxi, China. Land use comes from EULUC-China 2.0 [1], and building footprints and heights from 3D-GloBFP [2] | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `wind_availability_by_hour.csv` | Measured power of wind farm site 1 (99 MW) in 2019 from the State Grid forecasting competition data [3], averaged by hour, divided by the nominal capacity and assigned to the hours of 2017 | The source record states no license; please credit [3] |

## Attribution

If you use these data, please credit the sources:

- OpenStreetMap data: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright.
- [1] Z. Li and B. Chen, "EULUC China 2.0: Essential Urban Land Use Categories Map across China for 2022," Zenodo, 2025. https://doi.org/10.5281/zenodo.15180905
- [2] Y. Che et al., "Building height of Asia in 3D-GloBFP," Zenodo, 2024. https://doi.org/10.5281/zenodo.12674244
- [3] Y. Chen and J. Xu, "Solar and wind power data from the Chinese State Grid Renewable Energy Generation Forecasting Competition," Scientific Data, vol. 9, 577, 2022. https://doi.org/10.1038/s41597-022-01696-6. Data: https://doi.org/10.6084/m9.figshare.17304221
