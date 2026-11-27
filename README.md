<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:070A10,55:0B2A33,100:0FB5A0&text=SLAM%202D%20%C2%B7%203D&fontColor=E8F3F1&fontSize=46&fontAlignY=36&desc=slam_toolbox%20%C2%B7%20RTAB-Map%20%C2%B7%20AMCL%20%C2%B7%20Gazebo&descAlignY=57&descSize=17&animation=fadeIn" alt="SLAM 2D · 3D : slam_toolbox · RTAB-Map · AMCL · Gazebo" width="100%" />

<p>
  <img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2 Humble" />
  <img src="https://img.shields.io/badge/Gazebo-Fortress-F58113?style=flat-square" alt="Gazebo Fortress" />
  <img src="https://img.shields.io/badge/SLAM-slam__toolbox-0B7285?style=flat-square" alt="SLAM slam_toolbox" />
  <img src="https://img.shields.io/badge/RTAB--Map-3D-B91C1C?style=flat-square" alt="RTAB-Map 3D" />
  <img src="https://img.shields.io/badge/Nav2-navigation-0B7285?style=flat-square" alt="Nav2 navigation" />
</p>

<p><b><a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · <a href="https://github.com/lacinasidibe114-sudo">Tous mes projets</a></b></p>

</div>

## En bref

Ce workspace compare deux façons de **cartographier puis se localiser** avec un robot différentiel simulé :

- **2D** : LiDAR 360 points (portée 0,12 à 12 m) → `slam_toolbox` pour la carte, puis **AMCL** pour la localisation.
- **3D** : LiDAR 16 canaux × 720 points → **RTAB-Map** pour la cartographie 3D, puis RTAB-Map en mode localisation.

Le robot, les contrôleurs et le monde Gazebo sont identiques dans les deux cas, ce qui permet de comparer les approches à scénario constant.

## Pipeline

```mermaid
flowchart LR
    subgraph SIM["Gazebo Fortress · monde warehouse"]
        R["Robot différentiel<br/>diff_drive_controller"]
        L2["LiDAR 2D<br/>360 pts"]
        L3["LiDAR 3D<br/>16 × 720 pts"]
    end
    L2 -->|/scan| ST["slam_toolbox"] --> M2[("map.pgm / map.yaml")]
    M2 --> AMCL["AMCL<br/>+ map_server"]
    L3 -->|/scan/points| RT["RTAB-Map SLAM"] --> M3[("data.db")]
    M3 --> RTL["RTAB-Map<br/>localisation"]
    AMCL --> TF(["map → odom"])
    RTL --> TF
```

## Packages

| Package | Rôle | Lancement |
|---|---|---|
| `robot_description` | URDF/Xacro, variantes LiDAR 2D (`gazebo_2D.xacro`) et 3D (`gazebo_3D.xacro`), monde `warehouse.sdf` | `display.launch.py`, `gazebo_complet.launch.py`, `gazebo_3d.launch.py` |
| `controller` | `diff_drive_controller` (entraxe 0,18 m, rayon de roue 0,033 m) | chargé par les launch Gazebo |
| `robot_mapping` | Cartographie 2D (`slam_toolbox`) et 3D (`rtabmap_slam`) | `slam_toolbox.launch.py`, `Rtabmap.launch.py` |
| `robot_localisation` | Localisation sur carte connue : AMCL ou RTAB-Map | `gobal_isaac.launch.py`, `rtabmap_loalisation.launch.py` |

Les cartes de référence (`maps/small_house`) sont versionnées : `map.pgm`/`map.yaml` pour la 2D et `data.db` pour RTAB-Map.

## Démarrage rapide

```bash
git clone https://github.com/lacinasidibe114-sudo/Tuto.git ~/slam_ws
cd ~/slam_ws
rosdep install --from-paths src -y --ignore-src
colcon build && source install/setup.bash

# 2D : simulation + SLAM puis localisation AMCL
ros2 launch robot_description gazebo_complet.launch.py
ros2 launch robot_mapping slam_toolbox.launch.py
ros2 launch robot_localisation gobal_isaac.launch.py map_name:=small_house

# 3D : simulation LiDAR 3D + RTAB-Map
ros2 launch robot_description gazebo_3d.launch.py
ros2 launch robot_mapping Rtabmap.launch.py
ros2 launch robot_localisation rtabmap_loalisation.launch.py
```

## Ce que j'en retiens

- La 2D (`slam_toolbox` + AMCL) reste plus légère et suffisante pour un environnement intérieur plan.
- RTAB-Map apporte une carte 3D exploitable et une meilleure fermeture de boucle, au prix d'un coût CPU et mémoire nettement plus élevé.
- Prochaine étape : mesurer l'erreur de trajectoire et la fréquence de mise à jour des deux approches sur le même parcours.

> Une version conteneurisée de ce workspace (ROS 2 Jazzy) est disponible dans [`ros2_docker_project`](https://github.com/lacinasidibe114-sudo/ros2_docker_project).

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:0FB5A0,45:0B2A33,100:070A10" width="100%" alt="" />

<sub><b>Lacina Sidibé</b> · Élève-ingénieur Robotique &amp; IA · <a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · en recherche de PFE 2027</sub>

</div>
