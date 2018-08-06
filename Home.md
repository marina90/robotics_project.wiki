list of commands in order to launch armadillo:
***

1. cmd window1: roslaunch armadillo2 armadillo2.launch (with params) ---> OR WITH THE LAUNCH FILE  
2. cmd window2: rviz
3. cmd window3: rosservice call /services/lift_arm  -->activate the arm server
4. go to rviz and add (if doesnt exist already) motionplanning
5. make sure that move_group/motion_planning , planning_scene_topic  exist
6. make sure planning request (arm)
7. at the bottom of plan area pick a new initial state, press plan and than execute --> lift the arm to the requested initial state
(5+6+7 in rviz)