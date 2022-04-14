# Prerequisites

Raspberry Pi:
- We reccomend using a Raspberry Pi 4B. But any model **should** work.
- Fresh installation of Raspbian; we recommend using Raspbian Buster over the more recent bullseye release.
  - See [here](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/) for a guide on flashing and installing Raspbian onto your SD card. 
- Raspberry Pi camera module.
  - See [here](https://picamera.readthedocs.io/en/release-1.13/quickstart.html) for hardware installation instructions. Remember to enable camera input with `raspi-config`!
- A display

Ubuntu (desktop):
- A webcam or USB camera compatible with OpenCV. This should usually not require further configuration.

To follow the subsequent install procedure, you will also need `git`. This may be installed with `sudo apt install git`. 

# Install Procedure 
**1. Clone the repository.**
```
git clone https://github.com/albanjoseph/Signapse
```
**2. Enter the Signapse project directory**
```
cd Signapse
```
**3. Run the `setup.sh` script to install all dependencies.**
```
bash setup.sh
```
**4. Run the `build.sh` script to build Signapse.**
```
bash build.sh
```
**5. Launch Signapse by running the executable located in the ```bin/``` directory**
```
bin/Signapse
```