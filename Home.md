## Install Software
1. Download and install the [Arduino IDE](https://www.arduino.cc/en/Main/Software)
2. Open the Arduino IDE
3. Download and install [Teensyduino](https://www.pjrc.com/teensy/td_download.html)

### Set up the Arduino IDE
1. Set the board type in the Arduino IDE by selecting `Tools > Board > Teensy 3.2/3.1`
5. Set the board USB mode in the Arduino IDE by selecting `Tools > USB Type > Serial`
6. Set the serial port in the Arduino IDE

### Get Your Teensy Ready

1. Upload `File > Examples > Firmata > StandardFirmata` to your board.
3. Write down the port your board is using; you will need it in your sketch.

### Install the server prerequisites
```
# install Node Version Manager (nvm)
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash

# add these two lines to your ~/.bash_profile (to make sure `nvm` is loaded into your terminal shell properly)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
    
# install node version v10
nvm install v10 --lts
```

### Verification
Check these things to make sure your environment is set up correctly.

Make sure `nvm` is pointing to the right version of node:
```
nvm current
```
This should return something like:
```
v10.15.x
```
Make sure `node` is pointing to the right executable:
```
which node
```
This should return something like:
```
/Users/<your username>/.nvm/versions/node/v10.15.x/bin/node
```

Make sure `npm` is pointing to the right executable:
```
which npm
```
This should return something like:
```
/Users/<your username>/.nvm/versions/node/v6.4.x/bin/npm
```

### Run the server

Download and unzip an archive of the code from this repository: https://github.com/jamezilla/p5bots/archive/master.zip

In terminal, change directories to the `p5bots-master` folder, and run the following command to install all the packages needed by the server:
```bash
npm install
```

Install the `grunt` task runner:
```bash
npm install -g grunt-cli
```

You should now be ready to start the server:
```bash
grunt server
```

###Examples
Connect your teensy to your computer's USB port.

Run this command to find the name of the serial port your teensy is using:
```bash
ls -l /dev/cu.*
```
Open the file `p5bots-master/examples/board.js` in a text editor and replace `usbmodem5423051` with the value for your computer.

Open the file `p5bots-master/examples/index.html` in your web browser, you should now be able to click through these examples and run them.
