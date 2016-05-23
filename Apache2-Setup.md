_This step is optional but recommended._

In this step, we will setup Kali's Apache2 web server to host the PowerShell Payload that we generated earlier. In the next step, we will generate a PowerShell script that will download the payload, execute it, and then delete the file from the target computer. The reason for this is that the PowerShell Payload is about four times longer for Teensy to type than the script. Using a web server substantially reduces the time of the attack. It also allows you to change your payload without having to reprogram the Teensy.

## Apache2 Setup
Apache2 is fairly easy to setup and get running. Apache2 comes standard on a full Kali install. If you are using a different Linux Distro you may need to install it.

The first thing we are going to do is copy our payload into Apache2's web directory. Copy the payload on your desktop "t.bat" into the following folder. _You may need to do this as root._

`/var/www/html`

Now we will look at changing the port that Apache2 is listening on. This is useful for keeping web crawlers from finding your server. I like high order ports for tasks like this since the Teensy is the only thing that should be connecting to this web server. 

To change Apache2's port, edit `/etc/apache2/ports.conf`

Change the line that says `Listen 80` to the port that you want to use. I will be using port 12056.

`Listen 12056`

Save and exit.

Now we can get the service started.

`sudo service apache2 start`

You likely will not get a status message. You can check the service's status anytime using:

`sudo service apache2 status`

You should get a green light and several status messages indicating that the service is running.

If you want Apache2 to start automatically at boot you will need to issue the following command:

`sudo update-rc.d apache2 enable`

That's it for the setup. Now you can test the server to make sure it is handing out your payload upon request.
Go to another computer on your network and open the web browser of your choice. Put in the IP address, port, and file name of your payload. It should download your payload file. Make sure it matches the one saved on your desktop.

`http://192.168.1.101:12056/t.bat`

***
Next up is generating the encoded and compressed PowerShell script that Teensy will type.
