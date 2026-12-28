# Week 01: Linux Fundamentals & Development Environment

## Objective
Set up the ROS 2 workspace structure using the Ubuntu terminal, document the directory layout, and organize the Week 01 deliverables on GitHub.

## Commands Used
```bash
mkdir -p Week-01/screenshots
mkdir -p ~/ros2_ws/src
sudo apt update && sudo apt install -y tree
tree ~/ros2_ws > Week-01/workspace_structure.txt
tree ~/ros2_ws