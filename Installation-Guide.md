# Ubuntu
**1. Clone the repository.**
```
git clone https://github.com/albanjoseph/Signapse
```
**2. Follow the Automatic or Manual setup instructions below.**
## Automatic
**1. Enter the Signapse project directory**
```
cd Signapse
```
**2. Run the  `setup.sh` script.**
```
bash setup.sh
```
## Manual
**1. Install all dependencies**
```
sudo apt install gcc
sudo apt install cmake
sudo apt install libopencv-dev
```
**2. Build the executable**
```
cmake ./build
make Signapse
```