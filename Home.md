# Сheat sheet
## Build solution
`dts devel build -f --no-cache`

## Run solution
`dts duckiebot demo -l --demo_name circle_drive --duckiebot_name <DUCKIEBOT_NAME> --package_name circle_drive --image <IMAGE_NAME>`

<IMAGE_NAME> from build step summary, for example: 
`Final image name: duckietown/olympics-final-template:main-amd64`  
Example:
`dts duckiebot demo -l --demo_name circle_drive --duckiebot_name autobot03 --package_name circle_drive --image duckietown/olympics-final-template:main-amd64`

## Record bag-file with image from duckiebot
`docker -H <DUCKIEBOT_NAME>.local exec -it duckiebot-interface /bin/bash`  
`source /code/catkin_ws/devel/setup.bash`  
`rosbag record -O /data/team_name <DUCKIEBOT_NAME>/camera_node/image/compressed`  
`scp duckie@<DUCKIEBOT_NAME>.local:/data/team_name.bag ./`  

Example:  
`docker -H autobot03.local exec -it duckiebot-interface /bin/bash`  
`source /code/catkin_ws/devel/setup.bash`  
`rosbag record -O /data/team_name autobot03/camera_node/image/compressed`  
`scp duckie@autobot03.local:/data/team_name.bag ./`  

## Images extraction from bagfile
https://github.com/pro100kot/ros-bagfile-extraction