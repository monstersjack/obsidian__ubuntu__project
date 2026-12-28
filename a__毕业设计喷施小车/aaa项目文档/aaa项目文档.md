---
标题: aaa项目文档
创建时间: 2026-12-10
修改时间: 2026-12-29
---

## 其他论文方向

语义分割导航，slam建图
动态障碍物去除


VLN视觉语言导航


## 其他的灵感

[自主温室机器人、自主导航、植物健康监测](https://github.com/tommasocalzolari/simbiosys-greenhouse-robot)

![[Pasted image 20261128212031.png]]


![[Pasted image 20261128212235.png]]


[blog.csdn.net/kjb655/article/details/151579873?ops\_request\_misc=&request\_id=&biz\_id=102&utm\_term=mid360使用fast-lio建图&utm\_medium=distribute.pc\_search\_result.none-task-blog-2\~all\~sobaiduweb\~default-0-151579873.142^v102^pc\_search\_result\_base1&spm=1018.2226.3001.4187](https://blog.csdn.net/kjb655/article/details/151579873?ops_request_misc=&request_id=&biz_id=102&utm_term=mid360%E4%BD%BF%E7%94%A8fast-lio%E5%BB%BA%E5%9B%BE&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-0-151579873.142^v102^pc_search_result_base1&spm=1018.2226.3001.4187)

Mid360+Fast-lio感知建图+Ego-planner运动规划

[基于语义拓扑地图的视觉定位与导航\_哔哩哔哩\_bilibili](https://www.bilibili.com/video/BV1254y1f7iM/?spm_id_from=333.337.search-card.all.click&vd_source=ea35c10f59aa46851935d37df4345603)
[【TGRobot】农业机器人纯视觉导航路径跟踪实机演示\_哔哩哔哩\_bilibili](https://www.bilibili.com/video/BV1zJ3czUEdM/?spm_id_from=333.337.search-card.all.click&vd_source=ea35c10f59aa46851935d37df4345603)
![[Pasted image 20261211235147.png]]

|            |     |
| ---------- | --- |
| RandLA-Net |     |
|            |     |
|            |     |
|            |     |

## 要看的书籍

[【SLAM】补充-把3D点云地图转换成俯视图(鸟瞰图BEV)\_哔哩哔哩\_bilibili](https://www.bilibili.com/video/BV1QyLj63EQ9/?spm_id_from=333.337.search-card.all.click&vd_source=ea35c10f59aa46851935d37df4345603)


## 关键词

|             |                   |
| ----------- | ----------------- |
| 欧式聚类、DBSCAN | PCL 的欧式聚类和 RANSAC |
| RANSAC 直线拟合 |                   |
|             |                   |
| FAST-LIO2   |                   |
|             |                   |
|             |                   |
|             |                   |
|             |                   |

![[Pasted image 20261211010523.png]]

|          |     |
| -------- | --- |
| 位姿估计     | 定位  |
| 建立三维点云地图 |     |
|          |     |

| 地图 | 记录什么 | 用于什么 |
|---|---|---|
| 全局几何地图 | 大棚静态结构与通行关系 | 定位、选择目标行 |
| 全局语义地图 | 植株行、花盆、立柱等类别信息 | 行结构与任务路线 |
| 局部代价地图 | 当前障碍、枝叶侵入、未知区域 | 避障与局部规划 |