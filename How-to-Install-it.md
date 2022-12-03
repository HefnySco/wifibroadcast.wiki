
In my scenario I will run it on wlan1 to keep wlan0 for debugging and ssh connection.
I will also use RPI-ZeroW2

## Prerequisites

1. Install
`sudo apt-get install libpcap-dev`
`sudo apt install git`


2. Install Sodium lib [https://doc.libsodium.org/installation](https://doc.libsodium.org/installation)

downlaod code from [https://download.libsodium.org/libsodium/releases/](https://download.libsodium.org/libsodium/releases/) 

compile code:




    ./configure
    make && make check
    sudo make install
    


you will also need to link the library like the following:

`sudo ln -s /usr/local/lib/libsodium.so.23.3.0 /usr/lib/libsodium.so.23`

## Compiling WFB-NG


git clone https://github.com/HefnySco/wifibroadcast.git




    cd wifibroadcast
    make all
    

## Installing GStramer

### install a missing dependency

` sudo apt-get install libx264-dev libjpeg-dev`

   

    sudo apt-get install libgstreamer1.0-dev \
         libgstreamer-plugins-base1.0-dev \
         libgstreamer-plugins-bad1.0-dev \
         gstreamer1.0-plugins-ugly \
         gstreamer1.0-tools \
         gstreamer1.0-gl \
         gstreamer1.0-gtk3 \
		 gstreamer1.0-plugins-good \
    	gstreamer1.0-plugins-bad \
    	gstreamer1.0-libav















