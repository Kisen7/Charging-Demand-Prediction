<div align="center">

# Charging Demand


Connecting urban mobility, spatiotemporal demand prediction, and charging station planning. Research across Shenzhen and Shanwei, presented through the original paper figures.


[Research page](https://Kisen7.github.io/Charging-Demand-Prediction/) · [Paper](https://doi.org/10.1109/ACCESS.2025.3582530) · [中文](README.zh-CN.md)


</div>


## Research framework


![Figure 1 · Complete framework · IEEE Access, 2025](docs/assets/paper/framework.png)


The paper links mobility simulation, charging-demand calculation, transferable prediction, and siting and sizing optimization.

- **Demand calculation** — Markov-chain transitions and Monte Carlo sampling supplement travel data for charging-demand modeling.

- **Transferable prediction** — Vehicle ownership, population, GDP, and POI features connect source-city learning to a target city.

- **Station planning** — The journal study couples spatial demand with investment and user-satisfaction objectives.


<details>
<summary>2024 conference framework</summary>

![NPSIF 2024, Figure 1](docs/assets/paper/conference-framework.png)

</details>

## Research results


### Shenzhen demand


![Figure 5 · Shenzhen demand at 12:00 · IEEE Access, 2025](docs/assets/paper/shenzhen-demand.png)


The source-city demand distribution shown in the paper. The original geographic layout, color scale, and labels are retained.


### Shanwei demand


![Figure 7 · Shanwei demand at 12:00 · IEEE Access, 2025](docs/assets/paper/shanwei-demand.png)


The paper applies the transferable framework to Shanwei and visualizes the resulting spatial demand pattern.


### Station planning


![Figure 9 · Selected charging stations and capacities · IEEE Access, 2025](docs/assets/paper/station-planning.png)


The original station-planning figure connects candidate locations, service areas, and the selected capacities.


## Publications


**[Portable and Scalable Electric Vehicle Charging Demand Prediction Framework Based on Spatiotemporal Neural Networks](https://doi.org/10.1109/NPSIF64134.2024.10883132)**

Liqi Ye, Yutong Peng, Junyou Zhang, Qi Xi, Xiaolin Wang, Weida Huang. *NPSIF*, 2024, pp. 216–220.


**[A Comprehensive Framework for Adaptive Electric Vehicle Charging Station Siting and Sizing Based on Transferable Spatio-Temporal Demand Prediction](https://doi.org/10.1109/ACCESS.2025.3582530)**

Yutong Peng, Liqi Ye, Wenrui Ouyang, Qi Xi, Jing Wang, Xiaolin Wang. *IEEE Access*, 2025, Vol. 13 · pp. 109752–109770.


## Repository materials


| Material | Location |
| --- | --- |
| Research notebooks | [Repository files](https://github.com/Kisen7/Charging-Demand-Prediction) |
| Model weights | [best_model/](https://github.com/Kisen7/Charging-Demand-Prediction/tree/main/best_model) |
| Demand data | [charging_demand_with_poi_center_lat_lon.csv](https://github.com/Kisen7/Charging-Demand-Prediction/blob/main/charging_demand_with_poi_center_lat_lon.csv) |
| Planning analysis | [ev_opt.ipynb](https://github.com/Kisen7/Charging-Demand-Prediction/blob/main/ev_opt.ipynb) |


## Citation


```bibtex
@inproceedings{ChargingDemandPrediction2024,
  title = {Portable and Scalable Electric Vehicle Charging Demand Prediction Framework Based on Spatiotemporal Neural Networks},
  author = {Liqi Ye and Yutong Peng and Junyou Zhang and Qi Xi and Xiaolin Wang and Weida Huang},
  year = {2024},
  booktitle = {NPSIF},
  doi = {10.1109/NPSIF64134.2024.10883132}
}

@article{ChargingDemandPrediction2025,
  title = {A Comprehensive Framework for Adaptive Electric Vehicle Charging Station Siting and Sizing Based on Transferable Spatio-Temporal Demand Prediction},
  author = {Yutong Peng and Liqi Ye and Wenrui Ouyang and Qi Xi and Jing Wang and Xiaolin Wang},
  year = {2025},
  journal = {IEEE Access},
  doi = {10.1109/ACCESS.2025.3582530}
}
```
