# Flashing a new image

Only Linux/ubuntu kernel 4.14 works with Realsense SDK (VIO solution at the time of documentation). Also, all software setup is known to work with Ubuntu 16.04. The software doesn't require more than 10 GB of space. To be safe install on a 32GB SD card.
- Follow this [link](https://wiki.odroid.com/odroid-xu4/os_images/linux/ubuntu_4.14/ubuntu_4.14#ubuntu_16043_20171212) to download the image. [ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz](https://odroid.in/ubuntu_16.04lts/ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz)
- Get a micro SD card and insert into your PC. Download [Etcher software](https://www.balena.io/etcher/) to burn the image to the SD card.
- Press **Select Image** and browse to downloaded img.xz file to import the OS image. Press **Select Drive** and choose the inserted SD card on which the OS is to be flashed. Press **Flash** to complete flashing process. (IMAGE NEEDED)
- Insert the SD card onto Odroid and flip the boot switch on the right side of the SD card slot to **uSD** position. (IMAGE NEEDED)
- Power on Odroid.
- Connect Wifi adapter, Monitor through HDMI and other peripherals like keyboard and mouse (mostly need for initial setup only).
- Default password is: **odroid** (and should not be changed). Connect to Lab's wifi network and note down the IP. The IP is dynamic but should remain the same if always connected to the same network. IP is required for SSH (explained later) so rest of the setup can be done without monitor and keyboard/mouse.

# [SSH](https://www.ssh.com/ssh/command/) into the odroid (Laptop Only)

The odroid could be accessed through the terminal using another computer connected to the same network. 
- To enable ssh service on your own computer, in Ubuntu open terminal and enter the following command (enter password when prompted)
```
sudo apt-get install openssh-server
```
- Now to connect to odroid, power it on (and wait a few seconds) and make sure your computer is on the same network as the odroid. Open your terminal and type the following command
```
ssh odroid@<odroid's IP>
```
- Enter odroid's password (**odroid**) and now you will have access to the odroid via terminal.

# Setting up software

## [ROS (Kinetic)](http://wiki.ros.org/kinetic/Installation/Ubuntu)

The installation steps in the link above work properly. They are repeated again here.
1. Once you have access to the odroid (via SSH or directly using a monitor), type in the following commands in order
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```
```
sudo apt-get update
```
2. Install ROS Kinetic
```
sudo apt-get install ros-kinetic-desktop-full
```

Note: If you get
**E: Could not get lock /var/lib/dpkg/lock – open (11: Resource temporarily unavailable)**
**E: Unable to lock the administration directory (/var/lib/dpkg/), is another process using it.**
Then fix is to use:
**sudo killall apt apt-get**
Now retry step 2

3. Update ROS dependencies 
```
sudo rosdep init
rosdep update
```
4. Install rosinstall & building dependencies
```
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
```
```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
## Setting up ROS workspace and installing Terpcopter software

- In a terminal on Odroid, type the following commands to initialize workspace.
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make
```
```
source devel/setup.bash
```
- Install git
```
sudo apt install git-all
```
- Download Lunar-Rover software (in home directory)
```
cd ~
git clone https://github.com/zlacey1234/Lunar-Rover-2020.git
```
- Copy the "Odroid" folder from the home directory to the workspace "src" folder
```
cp -r ~/Lunar-Rover-2020/Odroid/* ~/catkin_ws/src
```
- Build the packages
```
cd ~/catkin_ws
catkin_make
```

## Installing Realsense software

### Realsense SDK
- Open a terminal window in Odroid and execute the following commands in order.
```
cd ~
git clone https://github.com/IntelRealSense/librealsense.git
sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev
sudo apt-get install libglfw3-dev
cd librealsense
./scripts/setup_udev_rules.sh
```
ODROID ONLY
```
./scripts/patch-realsense-ubuntu-odroid-xu4-4.14.sh
```
LAPTOP ONLY (Ubuntu 14/16/18 with LTS kernel) 
```
./scripts/patch-realsense-ubuntu-lts.sh
```
```
mkdir build
cd build
cmake ../ -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=false
sudo make uninstall && make clean && make && sudo make install
```
### Realsense-ROS
- *ddynamic_reconfigure* (dependency) (may be optional. directly try realsense-ros first)
```
cd ~/catkin_ws/src
git clone https://github.com/pal-robotics/ddynamic_reconfigure.git
cd ..
catkin_make
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
- realsense ros
```
cd ~/catkin_ws/src
git clone https://github.com/IntelRealSense/realsense-ros.git
cd realsense-ros/
git checkout `git tag | sort -V | grep -P "^\d+\.\d+\.\d+" | tail -1`
cd ..
catkin_init_workspace
cd ..
catkin_make clean
catkin_make -DCATKIN_ENABLE_TESTING=False -DCMAKE_BUILD_TYPE=Release
catkin_make install
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Odroid Desktop no launch bar fix: source: https://ubuntuforums.org/showthread.php?t=2337119
```
1) Open a hard terminal again using [Crtl]+[Alt]+[F1] - and log in if necessary
2) $ cd ~/.config/dconf
3) $ rm user
4) $ cp user.bak user
5) $ kill -9 -1
```
# Links for SD Card cloning

Resize and clone in linux: 
1) http://www.knight-of-pi.org/how-to-shrink-raspberry-pi-sd-card-images-with-gparted-and-dd/
2) https://askubuntu.com/questions/227924/sd-card-cloning-using-the-dd-command
3) https://www.cyberciti.biz/faq/linux-unix-dd-command-show-progress-while-coping/