Welcome to the Pi Instructions wiki!

## Prepare Raspberry PI
1) Get NOOB iso
https://www.raspberrypi.org/downloads/noobs/

## Read Manual:
https://www.raspberrypi.org/learning/software-guide/quickstart/

## Format drive as FAT32 (quick format)
https://rufus.akeo.ie/
install

# Getting ready:

## Enable SSH
telnet x.x.x.x
sudo systemctl enable ssh
sudo systemctl start ssh

## Install Samba

Ubuntu Instructions
` cd /etc/samba/`
 `Sudo nano smb.conf`

Add share
`[home]`
`path = /home/pi/`
`public = yes`
`guest ok = yes`
`writable = yes`
`create mask = 0777`
------------
sudo service smbd stop
sudo service smbd restart
sudo service smbd start


Python GPIO

https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/

Pinouts:
https://raspberrypi.stackexchange.com/questions/40318/raspberry-pi-2-can-gpio-pins-29-40-be-used-gpio-gen-input-output-configurable-in

https://www.megaleecher.net/Raspberry_Pi_2_Schematic_And_Pinout_Diagram

Use board numberring

Take a look at default Pin state
https://www.raspberrypi.org/forums/viewtopic.php?t=35321

Pauls example:
https://drive.google.com/open?id=1aUXUdZlLn6DANOiQSuPxrF_O9oc9HQRc
Humidity Sensor (Adafruit)
https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/wiring

root@raspberrypi:/home/pi/PyFlaskTut_Virt/Adafruit_Python_DHT/examples#
 python AdafruitDHT.py 22 23q5

Flask (Web app)
mkdir VirtualPython
cd VirtualPython
virtualenv venv
source venv/bin/activate

pip install Flask
pip install flask_bootstrap

Start app:
	source venv/bin/activate
(in py = No virt)  python app.py.py
	if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)









	


