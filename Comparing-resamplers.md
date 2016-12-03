### Description

Receiver and sender were running on two laptops connected via ethernet.

### roc-send to roc-recv (writing to file)

#### receiver

    $ roc-recv -vv :12345 -1 -o rocsend_rocrecv_file.wav

#### sender

    $ sox -n -t wav -r44100 -c2 sine.wav synth 30 sine 300
    $ roc-send -vv <ADDR> -i sine.wav

### roc-send to roc-recv (playing to default sink, recording from monitor)

#### receiver

    $ roc-recv -vv :12345 -1
    $ parecord -r -v -d <DEVICE>.monitor > rocsend_rocrecv_pamon.wav

#### sender

    $ sox -n -t wav -r44100 -c2 sine.wav synth 30 sine 300
    $ roc-send -vv <ADDR> -i sine.wav

### roc_sink to roc-recv (writing to file)

#### receiver

    $ roc-recv -vv :12345 -1 -o rocsink_rocrecv_file.wav

#### sender

    $ pactl load-module module-roc-sink dest=<ADDR>
    $ play -n synth 30 sine 300

### roc_sink to roc-recv (playing to default sink, recording from monitor)

#### receiver

    $ roc-recv -vv :12345 -1
    $ parecord -r -v -d <DEVICE>.monitor > rocsink_rocrecv_pamon.wav

#### sender

    $ pactl load-module module-roc-sink dest=<ADDR>
    $ play -n synth 30 sine 300

### pulseaudio tcp (playing to default sink, recording from monitor)

#### receiver

    $ /etc/init.d/avahi-daemon start
    $ pactl load-module module-native-protocol-tcp auth-anonymous=1
    $ pactl load-module module-zeroconf-publish
    $ parecord -r -v -d <DEVICE>.monitor > patcp_pamon.wav

#### sender

    $ /etc/init.d/avahi-daemon start
    $ pactl load-module module-zeroconf-discover
    $ play -n synth 30 sine 300

### pulseaudio rtp (playing to default sink, recording from monitor)

#### receiver

    $ pactl load-module module-rtp-recv sap_address=<IP>
    $ parecord -r -v -d <DEVICE>.monitor > partp_pamon.wav

#### sender

    $ pactl load-module module-null-sink
    $ pactl load-module module-rtp-send source=null.monitor destionation_ip=<IP>
    $ play -n synth 30 sine 300