[ROS2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debians.html)

[ROS2 Humble?](https://lkseng.github.io/posts/2024/01/07/ros-2-humble-on-raspberrypi-5.html)

# Installing ROS2 Jazzy

Due to the Pi 5 only supporting Ubuntu 23.1 and up, we are forced to used ROS2 Jazzy instead of Humble. Please note that these steps were done on Ubuntu 24.04.

## Step 1:
```
bash

locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```


## Step 2:
```
bash

sudo apt install software-properties-common
sudo add-apt-repository universe


```
## Step 3:

```
bash

sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

## Step 4:

```
bash

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

## Step 5:

```
bash

sudo apt update && sudo apt install ros-dev-tools
```

## Step 6:

```
bash

sudo apt update
```

## Step 7:

```
bash

sudo apt upgrade
```


## Step 8:
```
bash

sudo apt install ros-jazzy-desktop
```

## Step 9:

## Step 10: