This How To aims to provide users an overview of how to decode captured files using gr-gsm's `airprobe_decode.py`. We will use the same capture file that is used in the widely known [Airprobe How-To](https://srlabs.de/airprobe-how-to/). The link to the capture file there is broken, therefore we will add that file to gr-gsm's _examples_ repository soon. 

Decoding BCCH
---------------
First let's take a look on the Broadcast channel.

We start wireshark at the beginning (see [here](https://github.com/ptrkrysik/gr-gsm/wiki/Usage#analyzing-gsm-messages-in-the-wireshark) for more info), so we can analyze the decoded messages.

Next start `airprobe_decode.py` with the following options:
```
airprobe_decode.py -c vf_call6_a725_d174_g5_Kc1EF00BAB3BAC7002.cfile -s $((100000000/174)) -a 725 -m BCCH -t 0
```
`-c` is specifying the cfile formatted file vf_call6_a725_d174_g5_Kc1EF00BAB3BAC7002.cfile

`-s` specifies the sample rate of the capture, which is dependent on the hardware. The file we are working on was captured with a sample rate of 100e6, but with a decimation of 174. That's why we perform the division `100000000/174`, and put in inside the `$((.....))` so that it is evaluated by your command line before passing it to the program. If you have no decimation, you don't have to do this. 

`-a 725` tells the app the ARFCN of the capture

`-m BCCH` is the channel type we are using

`-t 0` specifies the timeslot

The output in Wireshark should look like on the following screenshot:

![Wireshark Immediate Assignment](images/immediate.png)



