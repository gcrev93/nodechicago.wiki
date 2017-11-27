# https://aka.ms/NBNov

## Wifi SSID: vummiv 
## No Password

# 0. Prerequisites
All you need to bring is a sense of adventure! ...and a laptop with a USB port.

### If you plan to follow the guided workshop (Particle Photon + Firmata/Johnny-Five), download and install

 - [Particle Build Username](https://login.particle.io/login?app=web-ide&redirect=https://build.particle.io/build),
 - [Azure Account -- Link for free trial](https://azure.microsoft.com/en-us/offers/ms-azr-0044p/)
 - [git](https://git-scm.com/)
 - [node](https://nodejs.org/en/) with npm v3 or greater
 - [USB driver installer -- Windows only](https://docs.particle.io/guide/getting-started/connect/photon/#installing-the-particle-driver) 
 - A simple code editor such as Atom, Sublime, or [Code](http://code.visualstudio.com)


During the course of the workshop, you may also need to download of some libraries/tools via ``npm install`` or ``git clone``, but these do not need to be done in advance.

# 1. Particle Photon Setup & Intro to Johnny Five
Before starting this workshop, be sure you are connected to the MSFTGuest Wifi. You will need to submit a small form. 

## Claiming your Photon and putting it on the Wifi

1. Be sure you have the particle-cli installed. The command is `npm install -g particle-cli`

2. Once your Photon is plugged in to your laptop look at flashing light. If it is flashing green, press and hold the setup button until it is flashing a dark blue. If it is flashing blue, this means you are in setup mode.

3. Open a command prompt, and run the command `particle identify` and be sure to take note of your device ID. Next run the command `particle serial wifi`

4. Say **No** when it asks you to scan for networks. When it ask for the SSID type in **vummiv**. Then select the *Security Type* as **Unsecured**.

5. Once the board has found the wifi, it will restart, start to flash green and then flash a light blue. Once that light blue light is flashing slowly, the board is then ready for code.

6. Before executing code however, you will need to claim your device.You will need to get the Device ID number to claim it. Open up this [document](https://1drv.ms/x/s!AqurO8lAKVhz1RSafEd16nV1kiJ3) and find the Device Id number linked to your photon number printed on the front of your Particle Photon box, in black ink. 

**Please be sure you have the correct device, you do not want to claim another attendees board**

7. Once you have your Device ID, head to the [Particle Web IDE](https://build.particle.io/build) and login or register if you do not have an account. 

8. Once you are logged in, in the leftmost menu choose the fifth icon on the bottom left labeled *Devices*. Press the *ADD A NEW DEVICE* button, and enter the Device ID gotten from the document. Next name your photon (please dont forget it, it will be used in future tutorials), and the photon is yours :)

## Setting up the Particle Photon with VoodooSpark and Johnny-Five

1. Open the [Particle Web IDE](https://build.particle.io/build) and login, if not already.

2. Once you login, at the bottom right of the portal you will see the the name of your photon, the status light of the photon and the version of the board. 

3. In the left menu, choose the fifth icon on the bottom left labeled *Devices*. In the Devices tab, you will see the name of your photon with a dropdown arrow to the right of it. Press the dropdown arrow and be sure the System firmware target and the version number on the device matches.

4. Press the top icon on the bottom left menu labeled *Code*, you will either see a blank application or an example application will be open. If an example application is open, click on the 'Create New App' button. Name the blank application *voodoosparkcpp*

5. In another tab, open the [VoodooSpark code](https://raw.githubusercontent.com/voodootikigod/voodoospark/master/firmware/voodoospark.cpp). Copy and paste this code into the blank application in the Particle Web IDE.

6. In the top left menu of the IDE, press the *Save* button and then the *Flash* button. Your photon should flash several colors in a rapid blinking fashion. The footer bar will tell you the status of the Photon and when it is Ready. Once your Photon starts 'breathing' again, lets move on :)

## Grabbing Your Access Token
You have given your Photon a device name, in which you must remember. If you forget you can always find it in the Particle Build IDE. But you will also need to get and save your Photon Access Token for future steps in the workshop.

On the bottom leftmost menu, there is an icon that looks like a gear, labeled *Settings*. Open up the settings page, and copy and paste your access token into a safe place.

# 2. Intro to Johnny Five

[Johnny Five](http://johnny-five.io/) is a great, easy way to control hardware components using JavaScript. Below we will be doing the Hello World of the hardware world, Blinky Blinky.

You now have VoodooSpark firmware on your Particle! We can now run Node.js applications on our device. 

1. Create a new folder on your local machine and initialize a new Node program using (on your terminal):
```
npm init -y
```

2. Install the Particle.io and Johnny-Five packages into your project by running (on your terminal):
```
npm install --save -g particle-io
npm install --save -g johnny-five
```

3. Create a new file called `app.js` and import the node modules needed. When using the instantiating the Particle module, you will need to include your Access Token and Device Id (what you named the Photon, not the ID from the form), so your device can be found over wifi. 

If you dont remember where to find your Token and Device Id, your unique access token found in your browser Particle IDE > Setting > Access Token and your device id can be found in your browser Particle IDE > Devices and you will see the names (Device ID in this case) of your photon.


```
var five = require("johnny-five");
var Particle = require("particle-io");
var board = new five.Board({
  io: new Particle({
    token: '[ACCESS TOKEN}',
    deviceId: '[Device NAME]
  })
});

````

4. Next insert the following Johnny Five code below. This will cause your pin D7 to blink. Pin D7 is a built in LED the photon has, so you wont have to connect one (yet ... ;) )

```
board.on("ready", function() {
  console.log("Device Ready..");
  var led = new five.Led("D7");
  led.blink();
});
```

5. Save and run your program!
```
node app.js
```

Full code found [here](https://github.com/gcrev93/nodechicago/blob/master/2017/blinky.js)

And voila! You have built your first NodeBot. To see how to use Johnny Five to simply control other types of hardware components, look [here](http://johnny-five.io/examples/). It will be showing code using Arduino, so be sure to change the pin numbers that actually match with the photon. The wiring examples should be very similar with that of the photon.


# 3. Assembling Your Chassis
![Parts](https://github.com/hxlnt/feather-nodebot/blob/master/how-to_photos/Parts.jpg)

These are instructions for making a basic driving bot. If you've set your sights on winning the challenge, you'll likely need to customize your bot beyond this basic kit. 

1. Assemble the chassis kit. Refer to the images below for guidance. 

![Attach motor to chassis](https://github.com/hxlnt/feather-nodebot/blob/master/how-to_photos/AttachMotorToChassis.jpg)

![Chassis assembled](https://github.com/hxlnt/feather-nodebot/blob/master/how-to_photos/ChassisAssembled.jpg)

2. Push one end of a thick black wire through the top metal loop on one motor and bend the wire end into a hook to affix it to the loop. *Hint: Solder will provide a more stable connection, but this will work for testing purposes.* Hook a thick red wire into the bottom metal loop of the motor. Repeat these steps for the other motor.
2. Carefully feed the loose ends of the 4 wires through the holes in the chassis so that the emerge out of the platform. Affix the free ends of the motor wires to the screw terminals in the H-bridge (red-black-red-black). *Hint: To affix a wire to a screw terminal, use a screwdriver to loosen the screw, push the wire into the door firmly, then tighten the screw well. See the photo below.*

![Attach wires to H-bridge](https://github.com/hxlnt/feather-nodebot/blob/master/how-to_photos/AttachWiresToHBridge.jpg)

3. Gently plug the Photon board into the breadboard. Push firmly until it is seated all the way into the breadboard.
4. Attach six female-male jumper wires to the pins of the H-bridge as shown in the photo above. Connect the two pins labeled motor 1 to the Photon's pin D0 and pin D4. Connect the two pins labeled motor 2 to the Photon's pin D1 and pin D5. Connect H-bridge GND to the ground rail (-) of the breadboard. Connect H-bridge VCC to the power rail (+) of the breadboard. 
5. Use a male-male jumper to connect the same breadboard ground rail (-) to the GND pin of the Photon.
6. Add 4 AA batteries to the battery holder. Plug the black wire into the ground rail. Then, plug the red wire into the power rail. *Hint: You might want to leave the red wire unplugged until you're ready to drive the car in lieu of an on/off switch.*
7. *Optional: Add an on/off switch to your bot by following the circuit diagram below.*
8. Plug in the USB power bank to the micro USB slot of the Photon board. If your battery pack's red wire is not plugged in, confirm that the black wire from the battery pack is plugged into the ground rail, then plug in the red wire from the battery pack into the power rail. You should see red and blue lights on on the Photon board and a red light on on the H-bridge.
9. Use a ziptie, rubber band, tape, or other mechanism to hold the breadboard, battery pack, and USB power bank to the chassis platform.

Your circuit should look like this. **Note that H-bridges vary in design and screw terminal order and pin order might be different. Refer to the markings on your H-bridge rather than the specific pin order shown in the diagram. The right motor pins should go to pins D0 and D4; the left motor pins should go to pins D1 and D5.**

![](http://nodebots.codemash.org/assets/wirings/nodebot_bb.png)

# 4. Making The Bot Move

Congrats! You are now at the part where we can really have some fun !

1. First is to make sure you have the proper node modules (if you followed past steps you should already have these installed).

`npm install -g johnny-five`

`npm install -g particle-io`

2. Create a file in your working directory named *app.js*

3. Import your node modules into the code and setup up your Photon

```
var five = require("johnny-five");
var Particle = require("particle-io");

var board = new five.Board({
  io: new Particle({
    token: '4454731742f262fcb07e21106219cf024c7f5743',
    deviceName: 'GabbyPhoton'
  })
});
```

4. Create your right wheel and left wheel objects once you are connected to your board, and set the speed. 

```
board.on("ready", function() {
  console.log('ready');

  var rightWheel = new five.Motor({
    pins: { pwm: "D0", dir: "D4" },
    invertPWM: true
  });

  var leftWheel = new five.Motor({
    pins: { pwm: "D1", dir: "D5" },
    invertPWM: true
  });

  var speed = 255;

});
```

5. Following the speed, you want to include the functions for direction, using the definitions Johnny Five has for the left and right wheels. We will also add an exit function, for exiting the application.

```
  function reverse() {
    leftWheel.rev(speed);
    rightWheel.rev(speed);
  }

  function forward() {
    leftWheel.fwd(speed);
    rightWheel.fwd(speed);
  }

  function stop() {
    leftWheel.stop();
    rightWheel.stop();
  }

  function left() {
    leftWheel.rev(speed);
    rightWheel.fwd(speed);
  }

  function right() {
    leftWheel.fwd(speed);
    rightWheel.rev(speed);
  }

  function exit() {
    leftWheel.rev(0);
    rightWheel.rev(0);
    setTimeout(process.exit, 1000);
  }
```

6. In order to control the device with these functions, we will use the keypad and set a keyMap and accept Standard Input. Insert this code after the exit function.

```
var keyMap = {
    'up': forward,
    'down': reverse,
    'left': left,
    'right': right,
    'space': stop,
    'q': exit
  };

  var stdin = process.stdin;
  stdin.setRawMode(true);
  stdin.resume();

  stdin.on("keypress", function(chunk, key) {
      if (!key || !keyMap[key.name]) return;      

      keyMap[key.name]();
  });
```

Full code [here](https://github.com/gcrev93/nodechicago/blob/master/2017/nodebot.js)

# 5. IoT Hub

## Creating Your IoT Hub

*If you do not have you an Azure subscription,you can get an Azure free trial [here](https://azure.microsoft.com/en-us/offers/ms-azr-0044p/)*

1. Create your IoT Hub by going to the menu on the screen, pressing **New > Internet of Things > IoT Hub**
![](https://docs.microsoft.com/en-us/azure/includes/media/iot-hub-get-started-create-hub/create-iot-hub1.png)

2. In the IoT Hub blade, name and configure your IoT Hub
In the Name box, enter a name for your IoT hub. If the Name is valid and available, a green check mark appears in the Name box.
Select a pricing and scale tier. This tutorial does not require a specific tier. For this tutorial, use the free F1 tier.
In Resource group, either create a resource group, or select an existing one. For more information, see Using resource groups to manage your Azure resources.
In Location, select the location to host your IoT hub. For this tutorial, choose your nearest location.

![](https://docs.microsoft.com/en-us/azure/includes/media/iot-hub-get-started-create-hub/create-iot-hub2.png)

When you have chosen your IoT hub configuration options, click Create. It can take a few minutes for Azure to create your IoT hub. To check the status, you can monitor the progress on the Startboard or in the Notifications panel.

3. When you the IoT Hub is fully created in your Notifications, press **All Resources** in the left most menu. Select your IoT Hub. In the Shared access policies blade, click the iothubowner policy, and then copy and save the IoT Hub connection string in the iothubowner blade.
![](https://docs.microsoft.com/en-us/azure/includes/media/iot-hub-get-started-create-hub/create-iot-hub5.png)

# Linking Your Device to the IoT Hub

1. From command line, type ``npm install -g iothub-explorer``
2. After this process completes, edit the following command by replacing ``CONNECTIONSTRING`` with the Connection String you got from earlier steps and ``MYDEVICENAME`` with whatever you want to name your bot. Use numbers and letters only, and keep in mind that this name will be displayed publicly on the dashboard and identified to you, so *keep it professional, my friends.* 
```
iothub-explorer create MYDEVICENAME --connection-string --login "CONNECTIONSTRING"
```
After a moment, you should see some text displayed confirming your registration.

3. Take note of your device name as well as the connection string displayed in the command line tool (save them somewhere).

![](http://nodebots17-app.azurewebsites.net/b32559dc9aefb4ecee1030a4d3f315d9.jpg)

4. You should be able to see your device now listed in Device Explorer of your IoT Hub in the Azure Portal

## Adding your Sensors and Connecting Your Bot

### Hardware
- Particle Photon On Breadboard
- Push Button
- Resistor (found in photon kit)
- M/M and M/F Jumper Wires

### Circuit Diagram
![](https://github.com/gcrev93/nodechicago/blob/master/2017/images/IoTSnip.JPG?raw=true)

## Sending Messages From Your Board to Your IoT Hub

1. Start by being sure you have installed the following node modules

`npm install -g johnny-five`

`npm install -g particle-io`

`npm install -g azure-iot-device`

`npm install -g azure-iot-device-mqtt`

2. Next open up your text editor, in the same  and create a file names *iothub.js*

3. The first lines are to insert the installed Node Modules

```
var five = require('johnny-five')
var Particle = require("particle-io")
var Protocol = require('azure-iot-device-mqtt').Mqtt;
var Client = require('azure-iot-device').Client;
var Message = require('azure-iot-device').Message;
```

4. Next we will instantiate our client and out particle board. The connectionString used to instantiate the client, will not be your IoT connection string but the connection string you saved in the *Linking Your Device to the IoT Hub* step.

```
// String containing Hostname, Device Id & Device Key in the following formats:
//  "HostName=<iothub_host_name>;DeviceId=<device_id>;SharedAccessKey=<device_key>"

var connectionString = '[ConnectionString]';

// fromConnectionString must specify a transport constructor, coming from any transport package.

var client = Client.fromConnectionString(connectionString, Protocol);


var board = new five.Board({
    io: new Particle({
        token: '[AccessToken]',
        deviceName: '[DeviceName]'
    })
})
```

5. Now to insert the board and cloud communication setup code. With this snippet we will know if the board id connected to the IoT Hub or if there are any issues.  Next we will be entering the Johnny Five code, where you will see that everytime a button is clicked, it will send a message to your Hub.

```
board.on('ready', function () {

    var connectCallback = function (err) {
        if (err) {
            console.error('Could not connect: ' + err.message);
        } else {
            console.log('Client connected');

           client.on('error', function (err) {
                console.error(err.message);
            });

            client.on('disconnect', function () {
                clearInterval(sendInterval);
                client.removeAllListeners();
                client.open(connectCallback);
            });
        }
    };


    /* 

    JOHNNY-FIVE CODE GOES HERE
    
    */

    client.open(connectCallback);
})
```

6. You will insert the button code, where the `JOHNNY-FIVE CODE GOES HERE` comment is. When you press down on the button, it will send a signal to the LED at pin D0, it will also send a message to your IoT Hub letting it know the button has been pressed.

```
    button = new five.Button('D1');
    this.pinMode('D0', this.MODES.OUTPUT)


    // Inject the `button` hardware into
    // the Repl instance's context;
    // allows direct command line access
    board.repl.inject({
        button: button
    });

    // "down" the button is pressed
    button.on("down", function () {
        board.digitalWrite('D0', 1)

        var time = new Date();
        var data = JSON.stringify({ deviceId: 'GabbyPhoton', message: "button pressed", time:time });
        var message = new Message(data);

         client.sendEvent(message, printResultFor('send'));
    });


    // "up" the button is released
    button.on("up", function () {
        board.digitalWrite('D0', 0)
    });
```

7. Lastly you will need to add the callback function that is called in `client.sendEvent(message, printResultFor('send'));`

```
function printResultFor(op) {
    return function printResult(err, res) {
        if (err) console.log(op + ' error: ' + err.toString());
        if (res) console.log(op + ' status: ' + res.constructor.name);
    };
}
```

Full code [here](https://github.com/gcrev93/nodechicago/blob/master/2017/IoTButton.js)

# Building the IoT Hub Message Command Line App

There are several ways to view the messages sent to your IoT Hub, but one of the best ways is to build a command line so you can see the  messages being sent and received at the same time.

1. In the same directory, create a file named *receive.js*

2. Copy and paste the code below. Be sure to add the connection string of your IoT Hub that you got in the *Creating Your IoT Hub* step.

```
'use strict';

var EventHubClient = require('azure-event-hubs').Client;
var connectionString = '[IoT Hub Connection String]'
var printError = function (err) {
  console.log(err.message);
};

var printMessage = function (message) {
  console.log('Message received: ');
  console.log(JSON.stringify(message.body));
  console.log('');
};

var client = EventHubClient.fromConnectionString(connectionString);
client.open()
    .then(client.getPartitionIds.bind(client))
    .then(function (partitionIds) {
        return partitionIds.map(function (partitionId) {
            return client.createReceiver('$Default', partitionId, { 'startAfterTime' : Date.now()}).then(function(receiver) {
                console.log('Created partition receiver: ' + partitionId)
                receiver.on('errorReceived', printError);
                receiver.on('message', printMessage);
            });
        });
    })
    .catch(printError);
```

Full code [here](https://github.com/gcrev93/nodechicago/blob/master/2017/receive.js)

3. When you are finished with this code, open two command line windows. In one window run `node iothub.js` and run `node receive.js` in the other. You will see that when you press the button and make your LED blink, in one window it say **Message Enqueued** and in the other it will display the message created in the Johnny Five code.

You have now successfully completed the IoT Hub tutorial. :)


