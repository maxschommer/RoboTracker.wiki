Raspi Encode and Send Video: 

`ffmpeg -f video4linux2 -i /dev/video0 -c:v h264_omx -b:v 2000k -f avi pipe:1 | gst-launch-1.0 --gst-debug=3 fdsrc ! udpsink host=192.168.1.142 port=8090`

Note, replace the host with the i.p. address of the receiver device. 

Display video stream on receiver: 

`gst-launch-1.0 udpsrc port=8090 ! queue ! h264parse ! avdec_h264 ! xvimagesink sync=false`

Note that `port` must match that of the transmitter. 