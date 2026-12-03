# MMR Stack Integration PoC

![Integration CI](https://github.com/sauravyadav01/mmr-stack-poc/actions/workflows/ci.yml/badge.svg)

Proof-of-concept multi-repo CI pipeline integrating gazebo-sim, pcl-filter, and fast_LIMO (ROS 2 Humble) using vcstool and colcon inside Docker.

## Local Setup

1. Create workspace: mkdir -p ws/src
2. Import repos: vcs import ws/src < mmr.repos --recursive
3. Install dependencies: rosdep install --from-paths ws/src --ignore-src -r -y
4. Build: colcon build --symlink-install
