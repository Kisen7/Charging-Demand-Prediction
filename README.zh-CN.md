<div align="center">

# Charging Demand


连接城市出行、时空充电需求预测与充电站规划，以论文原图呈现深圳与汕尾的研究工作。


[研究主页](https://Kisen7.github.io/Charging-Demand-Prediction/) · [论文](https://doi.org/10.1109/ACCESS.2025.3582530) · [English](README.md)


</div>


## 研究框架


![图 1 · 完整研究框架 · IEEE Access，2025](docs/assets/paper/framework.png)


论文将出行模拟、充电需求计算、可迁移预测与选址定容优化连接为完整流程。

- **需求计算** — 通过马尔可夫转移和蒙特卡洛采样补充出行数据，构建充电需求。

- **可迁移预测** — 通过车辆保有量、人口、GDP 和 POI 特征连接源城市学习与目标城市预测。

- **充电站规划** — 期刊研究将空间需求与投资成本、用户满意度目标结合。


<details>
<summary>2024 会议论文原始框架</summary>

![NPSIF 2024，图 1](docs/assets/paper/conference-framework.png)

</details>

## 研究结果


### 深圳需求


![图 5 · 深圳 12:00 充电需求 · IEEE Access，2025](docs/assets/paper/shenzhen-demand.png)


论文中源城市的充电需求分布，保留原图的地理布局、色标与标注。


### 汕尾需求


![图 7 · 汕尾 12:00 充电需求 · IEEE Access，2025](docs/assets/paper/shanwei-demand.png)


论文将可迁移框架应用于汕尾，并展示其空间充电需求分布。


### 站点规划


![图 9 · 充电站选址及容量 · IEEE Access，2025](docs/assets/paper/station-planning.png)


原始规划结果图连接候选站点、服务区域与选定容量。


## 论文


**[Portable and Scalable Electric Vehicle Charging Demand Prediction Framework Based on Spatiotemporal Neural Networks](https://doi.org/10.1109/NPSIF64134.2024.10883132)**

Liqi Ye, Yutong Peng, Junyou Zhang, Qi Xi, Xiaolin Wang, Weida Huang. *NPSIF*, 2024, pp. 216–220.


**[A Comprehensive Framework for Adaptive Electric Vehicle Charging Station Siting and Sizing Based on Transferable Spatio-Temporal Demand Prediction](https://doi.org/10.1109/ACCESS.2025.3582530)**

Yutong Peng, Liqi Ye, Wenrui Ouyang, Qi Xi, Jing Wang, Xiaolin Wang. *IEEE Access*, 2025, Vol. 13 · pp. 109752–109770.


## 项目材料


| 材料 | 入口 |
| --- | --- |
| 研究笔记本 | [Repository files](https://github.com/Kisen7/Charging-Demand-Prediction) |
| 模型权重 | [best_model/](https://github.com/Kisen7/Charging-Demand-Prediction/tree/main/best_model) |
| 需求数据 | [charging_demand_with_poi_center_lat_lon.csv](https://github.com/Kisen7/Charging-Demand-Prediction/blob/main/charging_demand_with_poi_center_lat_lon.csv) |
| 规划分析 | [ev_opt.ipynb](https://github.com/Kisen7/Charging-Demand-Prediction/blob/main/ev_opt.ipynb) |


## 引用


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
