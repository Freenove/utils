# Description
This repository is derived from [raspberrypi/utils](https://github.com/raspberrypi/utils), and further encapsulates the ws2812, pwm, and servo libraries based on this.

****
The specific modifications are as follows:
1. Added `freenove_ws2812.h` and `freenove_ws2812.c` in `utils/piolib/examples` for the freenove_ws2812 library
2. Added `freenove_pwm.h` and `freenove_pwm.c` in `utils/piolib/examples` for the freenove_pwm library
3. Modified `CMakeLists.txt` in `utils/piolib/examples` to generate shared libraries and test files
4. Added `setup.py` in `utils/python` to set up the Python environment, compile code and generate shared libraries
5. Added `piolib_ws2812.py` in `utils/python` for the freenove_ws2812 library
6. Added `piolib_pwm.py` in `utils/python` for the freenove_pwm library
7. Added `piolib_servo.py` in `utils/python` for the freenove_servo library
8. Added `ws2812_demo.py`, `pwm_demo.py` and `servo_demo.py` in `utils/python` to test the freenove_ws2812, freenove_pwm, and freenove_servo libraries

# Usage
1. Clone the repository: `cd ~ && git clone https://github.com/Freenove/utils.git`
2. Install build tools, compile the code to generate shared libraries, and install the shared libraries to the Raspberry Pi 5 directory: `cd utils/python/ && sudo python setup.py`
3. Test:
* Navigate to the python directory: `cd ~/utils/python`
* Test WS2812 LED driver: `python ws2812_demo.py`
* Test PWM driver: `python pwm_demo.py`
* Test servo driver: `python servo_demo.py`

# How to customize Python libraries
1. Enter the examples directory: `cd ~/utils/python/examples`
2. Refer to the code in the directory and write your own code.
3. Modify the `CMakeLists.txt` file and add your written code to the `CMakeLists.txt` file.
4. Use cmake to create a build folder and load compilation files: `cmake -B build -S`
5. Enter the build folder and compile: `cd build && make`
6. Run the test file: `./xxx`
7. Install the library to the shared folder: `sudo make install`. After executing this command, the `libxxx.so` file will be automatically installed to `/usr/local/lib/`.
8. Enter the python directory: `cd ~/utils/python`
9. Write code to call the shared library based on Python's `ctypes` module. You can refer to the `piolib_xxx.py` files for this step.
10. Write test files and test: `python xxx_demo.py`. You can refer to the `xxx_demo.py` files for this step.

# utils
A collection of scripts and simple applications

* [dtapply](dtapply/) - A script that reads a Raspberry Pi `config.txt` and uses `dtmerge`
    to apply all its `dtparam` and `dtoverlay` directives to a base `.dtb` file.
* [dtmerge](dtmerge/) - A tool for applying compiled DT overlays (`*.dtbo`) to base Device
    Tree files (`*.dtb`). Also includes the `dtoverlay` and `dtparam` utilities.
* [eeptools](eeptools/) - Tools for creating and managing EEPROMs for HAT+ and HAT board.
* [kdtc](kdtc/) - A tool for compiling overlays with #includes, etc., as used in the kernel tree.
* [otamaker](otamaker/) - A tool for building Remote Update artefacts, as used by Raspberry
    Pi Connect Remote Update.
* [otpset](otpset/) - A short script to help with reading and setting the customer OTP
    bits.
* [overlaycheck](overlaycheck/) - A tool for validating the overlay files and README in a
    kernel source tree.
* [ovmerge](ovmerge/) - A tool for merging DT overlay source files (`*-overlay.dts`),
    flattening and sorting `.dts` files for easy comparison, displaying
    the include tree, etc.
* [pinctrl](pinctrl/) - A more powerful replacement for raspi-gpio, a tool for
    displaying and modifying the GPIO and pin muxing state of a system, bypassing
    the kernel.
* [piolib](piolib/) - A library for accessing the Pi 5's PIO hardware.
* [raspinfo](raspinfo/) - A short script to dump information about the Pi. Intended for
    the submission of bug reports.
* [rpieepromab](rpieepromab/) - A tool to update and manage the AB EEPROM partitions
    on a device in the Pi 5 family.
* [rpifwcrypto](rpifwcrypto/) - A command line application and shared library for the
    firmware cryptography service. Intended for use with Raspberry Pi Connect and
    secure-boot provisioner.
* [rpi-gpu-usage](rpi-gpu-usage/) - A tool for showing the per-process usage of the V3D GPU
    on Raspberry Pi 4 and 5.
* [rpi-manufacture-info](rpi-manufacture-info/) - Displays the manufacturing information
    provisioned in BCM2711 and BCM2712 OTP, including the SDRAM configuration.
* [rpi-pmic](rpi-pmic/) - A command line utility to report any stored PMIC events.
* [splashasm](splashasm/) - A tool for writing spi & i2c dumps for fast display at boot
* [vcgencmd](vcgencmd/) - A tool to send commands to the VideoCore firmware and
    display the results.
* [vclog](vclog/) - A tool to get VideoCore 'assert' or 'msg' logs
    with optional -f to wait for new logs to arrive.
* [vcmailbox](vcmailbox/) - A low-level tool giving access the VideoCore mailbox interface.

**Build Instructions**

Install the prerequisites with "sudo sh prerequisites.sh" - you need at least version 3.10 of cmake. Run the following commands to build and install everything, or see the README files in the subdirectories to just build utilities individually:

 - *cmake .*
    N.B. Use *cmake -DBUILD_SHARED_LIBS=1 .* to build the libraries in the subprojects (libdtovl, gpiolib and piolib) as shared (as opposed to static) libraries. Add -DCMAKE_INSTALL_PREFIX=/usr to override the default install path of /usr/local.
 - *make*
 - *sudo make install*
