# Leosim_ws

## Pre-requisites
- ROS2 Jazzy installation
- ssh key added to your GitHub: https://docs.github.com/en/authentication/connecting-to-github-with-ssh


## Installation

Clone the repository with:

```bash
git clone --recursive git@github.com:UoM-RSDP-Team-10/leosim_ws.git
```
Go into the workspace directory
```bash
cd leosim_ws
```

Install the dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
```

Build with colcon

```bash
colcon build
```

source the workspace

```bash
source install/setup.bash
```

## Some tricks

Register your workspace to a environment variable for quick terminal access, change `<installation_path>` to your installation path, for example `~/leosim_ws`:

```bash
echo "export LEOSIM_WS=<installation_path>" >> ~/.bashrc
```

So now when you reopen your terminal or source your `~/.bashrc`, you can quickly access the workspace with:

```bash
cd $LEOSIM_WS
```

With this, you can also add the following to your `~/.bashrc` to source the workspace automatically when you open a new terminal:

```bash
echo "source $LEOSIM_WS/install/setup.bash" >> ~/.bashrc
```

With this, you can now open a new terminal and have the workspace sourced automatically.