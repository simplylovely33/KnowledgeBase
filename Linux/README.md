# Linux
This is a README for recording the knowledge about configuring and operating Linux system.

## Common Command Line
### System Status
```
nvidia-smi # 查看显存使用量
ip a # 查看ip地址用于ssh
find . -name "*XXX*" # 查找在当前路径下的带有指定`XXX`关键字的文件
df -lh # 查看磁盘使用情况
ls -lh # 查看当前路径所有文件占用大小以及使用权限
```

### Image or Video
Ubuntu screen capture install command
```
sudo apt-get install kazam
```
WARNING: kazma is not support for ubuntu24.04, turn into OBS Studio
```
sudo apt install obs-studio
```
Convert images which have ext `.png` under current path into video
```
ffmpeg -framerate 30 -pattern_type glob -i "*.png" -c:v libx264 -pix_fmt yuv420p out
put.mp4
```

### SSH Connection
Use SSH tunnel to connect server
```
ssh -L PORT:localhost:PORT user@your.server.ip
```

### Docker
Search the running docker container
```
docker container ls
```
Search the running and stopped docker container
```
docker ps -a
```

### Debug
Using `gdb` to run the script step by step and report the error occur
```
gdb --args python3 /path/to/your/script.py
# In gdb mode：
# (gdb) run
# When program crash：
# (gdb) bt
```

## Environment Configuration
### Pip Mirror
Configure the different mirror source
```
pip install PACKAGE_NAME -i https://pypi.tuna.tsinghua.edu.cn/simple # Tsinghua
pip install PACKAGE_NAME -i https://mirrors.aliyun.com/pypi/simple # aliyun
pip install PACKAGE_NAME -i http://mirrors.cloud.tencent.com/pypi/simple # tencent
```

### Conda Mirror
Configure the Tsinghua download mirror by context in [.condarc](https://github.com/simplylovely33/ORBSLAM3-with-3DGS/blob/main/.condarc)
```
conda config
sudo gedit ~/.condarc  #  Copy the context into the file
conda config --show-sources
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple  #  Configure the pip download source
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple  #  Configure the pip download source
```

### Cudatoolkit
You can deploy the different versions of cudatoolkit for the different demand. All your need is to configure the corresponding environment variable.
```
export PATH=/usr/local/cuda-xx.x/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-xx.x/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
`cuda-xx.x` indicate your installed cudatoolkit version.

ERROR occur when using `NVIDIA GeForce RTX 5090` capability sm_120 is not compatible with the current PyTorch installation.
```
pip uninstall -y torch torchvision torchaudio  #  Delete the exist torch
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128  #  Install the sm_120 support torch 
```
### Dockerfile
Configurate a dockerfile which have nvidia cudatoolkit12.1 in ubuntu20.04, which service is support realsense2 SDK and opencv. 

**First**, using dockerfile to build the required image
```
docker build -t YOUR_IMAGE_NAME -f DOCKERFILE_PATH .
```

**Second**, using another terminal to open the host X11 graphics system
```
xhost +local:root
```

**Thirdly**, opening the container by the builded image 
```
docker run -it --rm \
  --gpus all \
  --network host \
  --env DISPLAY=$DISPLAY \
  --name YOUR_CONTAINER_NAME
  --privileged \
  YOUR_IMAGE_NAME /bin/bash
```

While using `cuda` in `Docker Container Environment`, you need to install the *[nvidia-docker-toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#tab-0-0-0)* first.

if the official instrument is failed, you can download the package manually. Example as follows:

search the github page of *[nvidia-docker-toolkit](https://github.com/NVIDIA/libnvidia-container/tree/gh-pages/stable/deb/amd64)*
Download the specific package
```
libnvidia-container1_1.14.1-1_amd64.deb      
libnvidia-container-tools_1.14.1-1_amd64.deb
nvidia-container-toolkit-base_1.14.1-1_amd64.deb
nvidia-container-toolkit_1.14.1-1_amd64.deb
```
Install the .deb by `dkpg`
```
sudo dpkg -i libnvidia-container1_1.14.1-1_amd64.deb
sudo dpkg -i libnvidia-container-tools_1.14.1-1_amd64.deb
sudo dpkg -i nvidia-container-toolkit-base_1.14.1-1_amd64.deb
sudo dpkg -i nvidia-container-toolkit_1.14.1-1_amd64.deb
```
Checkout the toolkit whether installed
```
nvidia-ctk --version
```

### SSH
Open the ssh remote without password input

First, enter the command in Windows PowerShell or cmd
```
ssh-keygen -t rsa -C "your_email@example.com"
```
the private identification will saved at `~/.ssh/id_rsa` continue `Enter` util:
```
Your identification has been saved in ~/.ssh/id_rsa.
Your public key has been saved in ~/.ssh/id_rsa.pub.
```
Second, upload the public key into the remote server at `~/.ssh/`
```
cat id_rsa.pub >> authorized_keys
chmod 600 authorized_keys
sudo systemctl restart sshd
```
Third, DIY your remote server at `~/.ssh/config`
```
Host SERVER_NAME
  HostName IP
  Port 22
  User ACCOUNT_NAME
```

### TurboVNC + VirtualGL
Using TurboVNC+VirtualGL to display the server windows on the host
```
sudo apt install turbovnc virtualgl
vncserver -geometry 1920x1080 :2
export VGL_DISPLAY=:2
export DISPLAY=:2
vglrun python YOUR_SCIPTS
```
In case the multi-windows will display in the same place, you can change the `~/.vnc/xstartup` content

First, install the dependency
```
sudo apt install openbox obconf
```
Second, change the file
```
vim ~/.vnc/xstartup
```
Third, delete all and add the new like:
```
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources

xsetroot -solid black
vncconfig -iconic &

openbox-session &
```

## Application Installation
**Clash-verge** installation package in[Download](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.0.3/Clash.Verge_2.0.3_amd64.deb)
```
sudo dpkg -i Clash.Verge_2.0.3_amd64.deb
```

**Anaconda** installation on [Tsinghua Mirror](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/?C=M&O=D) with required version (Example: [Anaconda3-2023.09-0-Linux-x86_64.sh](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-2023.09-0-Linux-x86_64.sh))
```
bash Anaconda3-2023.09-0-Linux-x86_64.sh
sudo gedit ~/.bashrc  #  Edit the environment
export PATH=~/anaconda3/bin:$PATH  #  Add environment variable
source ~/.bashrc  #  Save the environment
conda -V  #  Check anaconda version
```

**Pycharm(Community)** installation package in [Download](https://download.jetbrains.com/python/pycharm-community-2025.1.2.tar.gz?_gl=1*1xp5ksj*_gcl_au*MTQzMDYwMjcxOS4xNzUwMjE2MDMx*FPAU*MTQzMDYwMjcxOS4xNzUwMjE2MDMx*_ga*MTU2MTIxOTQxNC4xNzUwMjE2MDMy*_ga_9J976DJZ68*czE3NTAyMzE0MjckbzIkZzEkdDE3NTAyMzE2MjgkajU2JGwwJGgw)
```
tar -zxvf pycharm-community-2025.1.2.tar.gz
rm pycharm-community-2025.1.2.tar.gz && cd pycharm-community-2025.1.2
./bin/pycharm.sh
```
Remember choose the `Tools`->`Create Desktop Entry...` to load the Pycharm Community shortcut

**Cmake** installation package [Download](https://cmake.org/files/) (Example:[Cmake-3.26.0](https://cmake.org/files/v3.26/cmake-3.26.0.tar.gz))
```
tar -zxvf cmake-3.26.0.tar.gz
rm cmake-3.26.0.tar.gz && cd cmake-3.26.0
./bootstrap  #  Examination the cmake
(option) sudo apt install build-essential  #  if Cannot find appropriate Makefile processor on this system ERROR occur
(option) sudo apt-get install libssl-dev  #  if OPENSSL ERROR occur
make -j  # Complie the cmake
sudo make install #  Install the software or tool
```

**Cudatoolkit** installation. The torch version must align with the cuda version in [3D Gaussain Splatting](https://arxiv.org/pdf/2308.04079), so we install the convenient version [Cuda12.1](https://developer.nvidia.com/cuda-12-1-1-download-archive?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=runfile_local)
```
wget https://developer.download.nvidia.com/compute/cuda/12.1.1/local_installers/cuda_12.1.1_530.30.02_linux.run
sudo sh cuda_12.1.1_530.30.02_linux.run
```
If you have already install the driver, remember cancel the `driver` button.
```
echo 'export PATH=/usr/local/cuda/bin:/usr/local/cuda-12.1/bin${PATH:+:${PATH}}' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:/usr/local/cuda-12.1/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}' >> ~/.bashrc
echo 'export CUDA_HOME=/usr/local/cuda' >> ~/.bashrc
source ~/.bashrc
```

**Termius** installation. Failed to download from the official website, using `snapd` to install the app.
```
sudo apt install snapd
sudo snap install termius-app
(option) sudo snap remove --purge termius-app  #  In case enter the wrong info, clear all configuration
```

**MeshLab** installation
```
sudo apt install meshlab  #  Most convenient command
```

**openMVS** 

**openMVS** dependencies 

Eigen (Required) [download](https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.gz)
```
tar -zxvf eigen-3.4.0.tar.gz
rm eigen-3.4.0.tar.gz && cd eigen-3.4.0
mkdir build && cd build
cmake ..
sudo make install
```
Boost (Required)
```
sudo apt-get -y install libboost-iostreams-dev libboost-program-options-dev libboost-system-dev libboost-serialization-dev
```
OpenCV (Required)
```
sudo apt-get -y install libopencv-dev  #  Install the version which align with your operate system
```
CGAL (Required)
```
sudo apt‐get install libcgal‐dev libcgal‐qt5‐dev
```
VCGLib (Required), saved in the `openMVS` dir
```
git clone https://github.com/cdcseacave/VCG.git vcglib
```
installation
```
git clone --recurse-submodules https://github.com/cdcseacave/openMVS.git
cd openMVS
mkdir make && cd make
cmake .. -DVCG_ROOT="/path to vcglib/vcglib"
cmake --build . -j16 && cmake --install .
```

**COLMAP** [Installation](https://colmap.github.io/install.html)

Remember comment the environmental variable about the `Anaconda`
```
cd colmap
mkdir build && cd build
cmake .. && make -j && sudo make install
(Option) sudo apt install colmap    #    But without CUDA
```
If `ceres` problem occurs, then remove the compiled ceres,  using `sudo apt install libceres-dev`
**COLMAP** corresponding command
```
colmap model_converter --input_path /SPARSE_FOLDER --output_path /SPARSE_FOLDER/model.ply --output_type PLY  #  Use cameras/images/points3D.bin convert to .ply
colmap image_undistorter --image_path /IMAGE_FOLDER --input_path /SPARSE_FOLDER  --output_path ./UNDISTORTED_FOLDER --output_type COLMAP
```

**Docker** Installation and Configuration
```
# Update dependent package
sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
# Add docker repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o docker.gpg
sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
# Open docker service
sudo systemctl start docker
sudo systemctl enable docker
```
We need to configure the mirror source to accelerate the image pulling
```
vim /etc/docker/daemon.json
```
And add the follow content
```
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io"
    ]
}
```
Restart the docker service
```
sudo systemctl daemon-reload
sudo systemctl restart docker
```