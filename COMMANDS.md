#---------------Robo Diagnostics-----------------------------#

#----------- Setup Git --------------------------------------#
Create GitHub project directory on Ubuntu outside docker container.
Git operations recommended to be done from Ubuntu host.

git --version

## if git not installed
sudo apt update
sudo ap install git -y

## Configure Git identity

git config --global "YOUR_USERNAME"
git config --global user.email "YOUR_EMAIL_ID"

## Verify
git config --global --list

## Create project directory
mkdir -p ~/RoboDiagnostics
cd ~/RoboDiagnostics

## Initialize Git
git init

## rename master branch to main
git branch -m main

## Create folder structure on ubuntu host
cd ~/RoboDiagnostics

mkdir -p .github/workflows
mkdir -p ros_ws/src/robo_diagnostics/{launch,config,scripts,src,test}
mkdir -p tools/{incident_analyzer,rosbag,fleet_management}
mkdir -p docker/{ros,bridge,monitoring}
mkdir -p monitoring/{prometheus,grafana/dashboards}
mkdir -p tests/{integration,test_data}
mkdir -p docs/{architecture,troubleshooting,operations}
mkdir -p reports/examples

## Create README
cat README.md 

## Create .gitignore
cat .gitignore

## commit 

git status
git add .
git commit -m "Initial commit"

## Connect github

- Go to Github and create new repository with settings:
- On Ubuntu : ssh-keygen -t ed25519 -C "YOUR_GITHUB_EMAIL"
- Display public key: cat ~/.ssh/id_ed25519.pub
- Copy and paste into GitHub → Settings → SSH and GPG keys → New SSH key. This public key (stored in id_ed25519.pub ) is tied to your github account and computer. Private key is stored on your computer with no .pub extension (id_ed25519)
- test : ssh -T git@github.com
- connect repository : 
git remote add origin git@github.com:YOUR_USERNAME/RoboDiagnostics.git
git branch -M main  #rename to main if not
git push -u origin main


#------------------------------------------------------
# Docker volume bind mount: Bind ubuntu host project to Docker container 
- you need to create new docker container to bind ubuntu host files

sudo docker run -it --name ros_container --network host -v /home/akanksha/RoboDiagnostics:/root/RoboDiagnostics osrf/ros:noetic-desktop-full bash

- if you paste files in host location it will be synchronized to docker container location.

## verify bind mount. outside docker.

sudo docker inspect ros_container --format '{{json .Mounts}}'

#----------------------------------------------------------

# Create Package.xml file and CMakelists.txt inside robo_diagnostics package folder

cd /root/RoboDiagnostics/ros_ws
source /opt/ros/noetic/setup.bash
catkin_make

source /ros_ws/devel/setup.bash  
rospack find robo_diagnostics            #verify the package discovery.












