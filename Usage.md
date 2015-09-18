Usage
=====
There are many possible applications of *gr-gsm*. At this moment there is one application that is ready out of the box. It is improved replacement of the old *Airprobe* - the program that lets you receive and decode GSM control messages from *timeslot 0* on the broadcasting channel of a BTS. After installation of *gr-gsm* there are three python executables that will be installed:

`airprobe_rtlsdr.py`,

`airprobe_rtlsdr_capture.py`,

`airprobe_decode.py`,

Airprobe with RTL-SDR input
---------------
This program uses cheap RTL-SDR receivers as a source of the signal. It can be started by running from a terminal:
```
airprobe_rtlsdr.py
```
The window of the program contains amplitude spectrum of the signal drawn in real-time. The central frequency of the signal can be changed by moving *fc* slider. The GSM signal has bandwidth of around *200kHz*. By looking for constant hills on the spectrum of such width you can find a GSM broadcasting channel. After setting the *fc* slider to a carrier frequency of a broadcasting channel the program should immediately print content of subsequent messages on the standard output. 

If it doesn't happen, set *ppm* slider into different positions. The slider is responsible for setting devices clock offset correction. If the clock offset is too large the clock offset correction algorithm that is implemented in the program won't work. There is intentionally added upper of allowable clock offset - it was done in order to avoid adaptation of the algorithm to neighbour channels that would inevitably lead to instability. You can use the value set later by passing it as argument of the program:
```
airprobe_rtlsdr.py -p <correction>
```

Capturing and saving with RTL-SDR
-------------------------------------------
This program provides capability to save captured data to file. It supports both raw data in cfile format and gr-gsm's burst format, which are pre-processed GSM-bursts instead of raw signal data:
```
airprobe_rtlsdr_capture.py
```
We will add more information about capturing using this program later, for more information about the available options you can start the program with the `-h` flag:
```
airprobe_rtlsdr_capture.py -h
```

Airprobe decoding 
-------------------------------------------
This program provides capability to decode GSM messages from saved captures, for example recorded with `airprobe_rtlsdr_capture.py`:
```
airprobe_decode.py
```
The program supports both cfile and burst captures, and decoding of BCCH, SDCCH, TCH/F. Supported A5 ciphers for decryption are A5/1, A5/2 and A5/3. `airprobe_decode.py` is able to decode full-rate voice codecs GSM-FR, GSM-EFR, AMR 12.2, AMR 10.2, AMR 7.95, AMR 7.4, AMR 6.7, AMR 5.9, AMR 5.15, AMR 4.75.

For more information about the available options you can start the program with the `-h` flag:
```
airprobe_decode.py -h
```
A more detailed how to on the usage of `airprobe_decode.py` can be found in the [Decoding How To](https://github.com/ptrkrysik/gr-gsm/wiki/Usage:-Decoding-How-To)


Analyzing GSM messages in the Wireshark
-------------------------------------------
The *Airprobe* (file, rtlsdr) application sends GSM messages in *GSMTAP* format that was created by *Harald Welte* to the UDP port number 4729. Wireshark interprets packets coming on this port as GSM data with *GSMTAP* header and it is able to dissect messages.

On Debian like systems *Wireshark* can be installed with:
```
sudo apt-get install wireshark
```
To start *Wireshark* straight to analysis of the *GSMTAP* packets obtained from *gr-gsm*'s airprobe use following command:
```
sudo wireshark -k -f udp -Y gsmtap -i lo
````

If you want to avoid the risks caused by running *Wireshark* with root privileges follow this short howto:

https://ask.wireshark.org/questions/7976/wireshark-setup-linux-for-nonroot-user


Decoding hopping channels
---------------------
Decoding hopping channels can be achieved by feeding one input stream per hopping channel into the GSM Receiver block and connecting the *CX* port to a CX Channel Hopper block. At the current stage of development however, it is computationally expensive to split a wideband capture into multiple streams in real time. Therefore, the *gsm_channelize.py* app should be used to perform this task as a preprocessing step.

As an example, the following command will channelize my_wideband_capture.cfile, in this case a cfile captured at 925.2 MHz centered (ARFCN 975) and 20 Msps. As a result, 12 files will be generated for ARFCNs 975 - 1023 at 1 Msps each:
```
gsm_channelize.py -f my_wideband_capture.cfile -c 925.2e6 990 991 992 993 994 995 1019 1020 1021 1022 1023
```