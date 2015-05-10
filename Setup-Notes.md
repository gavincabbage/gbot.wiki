# Raspberry Pi Setup

1. Burned Raspbian to SD card and setup on first boot
  - enabled Camera, SSH and I2C
  - sudo apt-get update and upgrade
2. Added users, including gbot user, and added gbot to sudo group
3. Set up Wifi with wicd-curses
5. Cloned repo
4. Installed Python virtualenv
5. Built venv, including system site packages for smbus
  - required apt-get python-dev, python-smbus
6. Installed `redis`
  - http://redis.io/download

# Arduino Setup

Build and upload without IDE using sudar/Arduino-Makefile

Installed arduino-mk via apt-get
