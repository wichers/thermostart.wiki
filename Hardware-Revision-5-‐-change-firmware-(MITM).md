In order to change the firmware on the revision 5 of the Thermosmart a firmware push from the web server needs to take place. As the Thermosmart is cloud connected, we have to simulate that functionality. There are four steps to take, which can certainly be done with Linux, but are very easy to do with Windows 10/11. 

1. Setup a Mobile WIFI Hotspot on your local machine
2. Connect Thermosmart to your hotspot
3. Modify local hosts file so hw.thermosmart.nl is resolved to your local IP
4. Start firmware update server that simulates hw.thermosmart.nl

The following process has been tested with Windows 11 but should also work with Windows 10:

![hotspot1](https://github.com/wichers/thermostart/assets/578199/c7f24b43-eaf4-42d0-9caa-6ffbbe390cd2)

Make sure your connection is set to 2.4Ghz and enable your hotspot. You can now connect the Thermosmart to your machine.

![hotspot2](https://github.com/wichers/thermostart/assets/578199/c1100806-e4f5-4c3f-a422-b8c52770eee1)

Here you will see the IP address of your Thermosmart. Take note of this IP-address (on the example, this is 192.168.137.176), on your machine it will defer. The gateway address of your hotspot is the same as the client IP but the last octet should be changed to '1'. So your gateway IP becomes 192.168.137.1, you need to add this IP address to your hosts entry.

Open Notepad with Administrator permissions and open the hosts file (C:\Windows\System32\drivers\etc\hosts). Now you add the 'hw.thermosmart.nl 192.168.137.1' entry to your host file.

![hosts](https://github.com/wichers/thermostart/assets/578199/bd0f4408-e2c0-4d5b-b016-53ab162ba023)

Download the [latest](https://github.com/wichers/thermostart/releases/tag/1.0.2) Thermostart Firmware Utility. In case you don't want the prebuilt Windows binary you can download the utility [here](https://raw.githubusercontent.com/wichers/thermostart/main/services/web/thermostart/ts/utils.py).

<pre><kbd>
usage: tsfwutil serve [-h] [--port PORT] --username USERNAME --password PASSWORD --hw HW
                      [--enablepatch | --no-enablepatch] [--patch-hostname PATCH_HOSTNAME] [--patch-port PATCH_PORT]
                      [--do-not-patch-yourowl | --no-do-not-patch-yourowl]

options:
  -h, --help            show this help message and exit
  --port PORT           Server port to listen to
  --username USERNAME   Username used for device matching
  --password PASSWORD   Password used for decryption
  --hw HW               ThermoSmart hardware version
  --enablepatch, --no-enablepatch
                        --enablePatch firmware?
  --patch-hostname PATCH_HOSTNAME
                        The hostname/ip to patch
  --patch-port PATCH_PORT
                        The TCP port to patch
  --do-not-patch-yourowl, --no-do-not-patch-yourowl
                        Allow existence of my.yourowl.com or hw.yourowl.com in this firmware

D:\>tsfwutil.exe serve --port 80 --username ITXXXXX --password YYYYYY --hw 5 --enablepatch --patch-hostname homeassistant.local --patch-port 3888
INFO:root:Patching hostname to homeassistant.local
INFO:root:Patching port to 3888
INFO:root:Replacing 'hw.yourowl.com' domain with 'thermosmart'
INFO:root:Listening to port 80
INFO:root:Starting httpd...

</kbd></pre>

In the example above we start the webserver on port 80. The username and password should match the sticker that's on the Thermosmart. The patched hostname and port (homeassistant.local:3888) should match the host where you would like the Thermosmart to connect to. After starting the httpd server your Thermosmart will connect and will update its own firmware containing your patched hostname and port.