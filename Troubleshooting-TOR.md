# Troubleshooting TOR / TOR won't start

To send and receive via TOR, TOR needs to be running.
Here is a List of known Issue(s) which might cause a Problem

## Known Issues

### Foreign API Listener bound to '0.0.0.0:3415' (Windows)

There is a known Issue on Windows where TOR is unable to start if the Foreign API Listener is bound to `0.0.0.0:3415`

This may occur if Users changed their configuration as this Value will be set to `127.0.0.1:3415` by default from now on. 

**Solution:**
Set the Foreign API Listener to `127.0.0.1:3415` and restart the QT Wallet. 

You can do this by:
1) Start and unlock your wallet

2) Enter the Listener Settings by clicking the Gear Icon and selecting "Listeners"

   ![settings](https://github.com/mwcproject/docs/blob/master/static/img/gui2.png "Listener Page")  

3) Click on "Configure" for the HTTP Listener, and set the Listener IP to `127.0.0.1:3415`: 

  ![enable](https://github.com/mwcproject/docs/blob/master/static/img/gui4.png "FOREIGN API LISTENER")  