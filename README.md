# 🤖 Robot Transporte de Cajas

## 📌 Descripción
Este proyecto presenta un sistema robótico para el transporte de cajas desarrollado en ROS2, incluyendo modelado del robot, control y simulación en entorno virtual.

## 🧱 Arquitectura del sistema

El sistema está organizado en bloques funcionales:

- bloque_robot → Modelo del robot (URDF y mallas STL)
- bloque_control → Lógica de control del robot
- bloque_simulacion → Ejecución en Gazebo y configuración
- bloque_sensores → Adquisición de datos del entorno

## ⚙️ Tecnologías utilizadas
- ROS2
- Gazebo
- Python
- URDF

## 🚀 Ejecución

```bash
cd ~/robotscara
colcon build
source install/setup.bash
ros2 launch modeloo_robot archivo.launch.py

