> Work in progress. This workflow is not fully tested.

# Setup the Rasberry Pi
You will need an external screen for the steps 1 to 4.
1. Install Raspbian Lite on a Rasberry Pi. This can be easily achieved using [NOOBS](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up).
2. Allow remote ssh connections. This can be modified from :  
`sudo raspi-config`
3. Make sure that you are connected to the internet by pinging an external website such as :  
`ping google.com`
4. Note down the IP address. You can find it from :  
`ifconfig`