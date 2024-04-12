In order to change the firmware on the revision 5 of the Thermosmart a firmware push update from the webserver needs to take place. As the Thermosmart is cloud connected, we have to simulate that functionality. There are four steps to take, which can certainly be done with Linux, but in Windows this is very easy to do.

1. Setup a MITM (Man-in-the-middle) WIFI endpoint on your local machine
2. Connect Thermosmart to your local machine WIFI endpoint
3. Modify hosts file so hw.thermosmart.nl is resolved to your local IP
4. Start the firmware update server that simulates hw.thermosmart.nl