# Welcome to the Pianod-Remote wiki!

I will soon briefly document a basic setup of Pianod Remote. My particular example will be using a Raspberry Pi as our Pianod server, with audio out to a "dumb" speaker. Pianod-Remote will run on an android device. I will try to add detail and pics along the way. 

## What you need
1. Server with Pianod software and audio out
2. Speakers or someway to play your music
3. Android phone with Pianod Remote installed
4. Pandora account

### Server
I use a raspberry pi. Widely available and hugely popular this is a cheap, well supported way to get started. The RPI is so compact you can easily strap it to the back of a powered speaker or hide it anywhere rather than running wires. Mine has a wi-fi dongle installed and is tucked up on a high shelf behind my amplifier and speakers.

### Speakers
Use whatever you want! So long as you can get audio out from your server to the speakers. You will need to figure this out yourself. Usually it is just a matter of a cable. I use the 3.5 mm audio jack on the Raspberry Pi to connect to RCA in on my amplifier.

### Android phone
Currently the app requires minimum android version of 3.0 (Honeycomb). Your android device will need to be on the same network as your server (probably no reason they can't be on separate networks provided the right ports are forwarded etc...). The app is pretty simple so it should run on any android hardware supporting v3.0+

### Pandora Account
This can be a free one. In fact I haven't tested a paid one yet! let me know if there are bugs. Get one at pandora.com then make some stations, listen to some music. If you are looking at this app I'm guessing you already know how Pandora works...

## What you do

### Connect your devices
Basically make sure you can play some sound from your server. If you are using a raspberry pi get you Operating System installed. I use Raspbian, there is lots of help for this if you google it. Get your raspi hooked up to the network.

### Setup Pianod
For now check out deviousfish.com/pianod to download and install Pianod. I will put a blow by blow installation for Raspberry Pi when I get around to it

### Setup Pianod Remote
Install using the links from the readme on github.
Run the app and go to settings. 
Input your server's IP address and port
Put in your Pianod username and password
Put in your Pandora account username and password