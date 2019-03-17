# Initial pi zero setup
Note - For the below steps, you will be writing in files on the root of a linux file system as interpreted by windows.  It looks strange but rasbian knows what to do once it boots.  _**Very important**_ that when you are writing these files you use 'lf' line endings as opposed to 'crlf'.  If you use VSCode you will see this as a drop down in the bottom right hand corner of the editor.  Other editors have similar options
 
## flash an OS
use this link to get the OS loaded.  When you are downloading the OS get **rasbian lite**
This will also have you setup a wifi connection and place a  marker file to start an ssh server.  Please follow the note above for file editing.  Also here is a [sample wpa file](https://github.com/kamahl437/hackfiles/blob/master/wpa_supplicant.conf)

https://styxit.com/2017/03/14/headless-raspberry-setup.html

## If no wifi, ssh over usb
After you have an os but before you take the card out, use these directions to to enable network over USB.
navigate to the part of the page that says 'Say Bonjour' and download the bonjour drivers.
After this navigate to 'Connect Your PC to Raspberry Pi Zero via USB' and follow their directions.
https://www.makeuseof.com/tag/directly-connect-raspberry-pi-without-internet/

## SSH on to that bad boy
Take the card out and insert it in to your pi zero.  Insert a usb cable in to the port marked usb (not 'pwr in').
If using over wifi get your ip address from the network admin and type:

ssh pi@{pi ip address}

password will be 'raspberry'

If using over usb type:

ssh pi@raspberrypi.local

password will be 'raspberry'

## Build the program
### Python
https://raspberrypihq.com/making-a-led-blink-using-the-raspberry-pi-and-python/

### Java (Harder setup)
https://github.com/kamahl437/hackfiles/blob/master/javasetup.md
