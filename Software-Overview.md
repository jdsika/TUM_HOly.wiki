Eine Übersicht über alle Packages, launch files und nodes. Launch files und nodes in Reihenfolge starten.
## holy_controllers ##
Pakete _dynamixel_motor_ und _moveit_plugins_ werden für controller benötigt.
Der controller ersetzt das bioloid interface:

**4 launch files:**

**init_controller (init_controller.launch):** startet alles, Manager, controller, joint_state publisher und tf transform

**1. holy_manager (holy_manager.launch):** Manager für alle 18 controller für die joints  
**2. start_controller (start_controller.launch):** startet alle 18 controller  
**4. init_tf_transform (init_tf_transform .launch):** startet das Publishen von TF-transform, benötigt /joint_states

1 node:  
**3. holy_joint_state_publisher:** published alle Joint States in /joint_states

## moveit_config ##
Moveit Konfiguration, von Setup assistant generiert und leicht modifiziert für controller.

2 wichtige launch files:  
**1. move_group (move_group.launch):** startet move_group, für Planung und Ausführung von Trajektorien  
**2. moveit_rviz (moveit_rviz.launch):** rviz Visualisierung

## holy ##
User code package: Hier kommt unser code hin für Laufalgorithmen etc.

1 launch file:  
**1. init_holy (init_holy.launch):** startet ganzes System, controller (init_controller.launch) und move_group.launch

1 node:  
**walk:** Lauf-modus