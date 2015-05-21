Eine Übersicht über alle Packages, launch files und nodes. Launch files und nodes in Reihenfolge starten.  

**Usage:**  
launch file: [roslaunch package_name launch_file]  
node: [rosrun package_name node_name]  
## holy_controllers ##
Pakete _dynamixel_motor_ und _moveit_plugins_ werden für controller benötigt.
Der controller ersetzt das bioloid interface:

**4 launch files:**

_0. init_controller (init_controller.launch):_ startet alles, Manager, controller, joint_state publisher und tf transform

_1. holy_manager (holy_manager.launch):_ Manager für alle 18 controller für die joints  
_2. start_controller (start_controller.launch):_ startet alle 18 controller  
_4. init_tf_transform (init_tf_transform .launch):_ startet das Publishen von TF-transform, benötigt /joint_states

**1 node:**  
_3. holy_joint_state_publisher:_ published alle Joint States in /joint_states

## moveit_config ##
Moveit Konfiguration, von Setup assistant generiert und leicht modifiziert für controller.

** 2 wichtige launch files: ** 
_1. move_group (move_group.launch):_ startet move_group, für Planung und Ausführung von Trajektorien  
_2. moveit_rviz (moveit_rviz.launch):_ rviz Visualisierung

## holy ##
User code package: Hier kommt unser code hin für Laufalgorithmen etc.

** 1 launch file: ** 
_1. init_holy (init_holy.launch):_ startet ganzes System, controller (init_controller.launch) und move_group.launch

** 1 node:**  
_walk:_ Lauf-modus