On Drone Raspberry PI

1. make wlan card in monitor mode.
/home/pi/wfb-ng/scripts/make_monitor_mode.sh  wlan1

2. stream video to port 5600 of RPI

`raspivid -n -w 1280 -h 720 -b 1000000 -rot 180 -fps 15 -t 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay  ! udpsink host=127.0.0.1 port=5600`

3. Run Transmitter

`sudo ./wfb_tx -p 1 -u 5600 -K drone.key wlan1`


***

On GCS 

GCS can be a RPI or an ubuntu laptop.

make_monitor_mode.sh  wlan1

`sudo ./wfb_rx -p 1 -u 5600 -K drone.key wlan1`

and open QGC you should see video.






## IMPORTANT:

you need to run wfb_keygen to generate a key pair gs.key & drone.key.
drone.key should be on RPI drone and gs.key should be in GCS