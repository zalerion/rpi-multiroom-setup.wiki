If you would like to personalize your setup further you can simply adapt the config files:

## LADSPA EQ and DSP

The dsp plugin will be configured directly into the alsa config file. (/etc/asound.conf).

Configuration is done in the eq file: (/etc/ladspa/eq.txt)

Further plugins can be hosted there (convenient) or in the asound.conf file (adapt file and routing. Check alsa ladspa documentation for parameters).

For more information please refer to the creators site. Especially for the dsp itself the manual will be very helpful as the quickinfo will not give any useful results.

For quick information use  analyseplugin /usr/lib/ladspa/"plugin-name.so". In general you will get: input and output channels (important for matching your channels when e.g. there are two in one out) and possible parameters including their range and defaults.

## MPD

/etc/mpd.conf

This is the standard config file for MPD. It will be used if you selected a single MPD server.

/etc/mpdX.conf 

X will be numbered 1,2,3....

Those will be used for multiple mpd servers. The X corresponds to the numbering presented in the setup. Also the port where to find the server and any individual file. 
E.g. mpd4.conf will be configured to port 6604, will have statefile state4, will stream to /tmp/fifo4...

The name entered at setup will be displayed as output name within the server.


## SNAPSERVER

/etc/snapserver.conf

Here all the MPD servers /tmp/fifo will be read to be put into a multiroom stream.

Stream names are taken from the setup, equal to the names of the MPDs output streaming there.

If bluetooth was selected, a BluetoothStream is configured.

All streams defaulted to 44100:16:2. This was done due to my experience that this setup will cause the fewest problems.
By now the default is 48000 because problems seem to be gone. If you experience dropouts, specifically only on the Pi zero whilst Pi3/4 work fine, changing to 44100 might solve your problem.




## ALSA
/etc/asound.conf

Different soundcards, used to separate snapclients and bluetooths streams.

Bluetooth comes in via !default, gets routed to a conversion and is then fed to the snapserver.
Snapclient gets an own card, routed to the output.

If you want to use a different card (Hifiberry, JustBoom,...), configurate that card and plug snapclient there.

for more than 8 Loopbacks: 
echo "options snd-aloop enable=1,1,... index=0,1,..." > /etc/modprobe.d/alsa-loopback.conf

## AUTOSTART
/etc/rc.local

this is configured to call the following:

/etc/autostart.sh -> starts:
snapclient -s snapclient & #-># snapclient that feeds to the soundcard (-s) with the name snapclient, continue with next calls (&)

sudo mpd mpd0.conf

...

sudo mpd mpdX.conf #-># starts mpd servers with different configurations

and

/etc/automount.sh -> just mounts the defined path, if made permanent while setup. Empty otherwise.