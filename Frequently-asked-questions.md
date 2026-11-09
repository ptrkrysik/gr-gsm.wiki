## I have installation problems

Start with the page [Installation](Installation), in particular with its sections "An older installation" and "Common problems". Most failures are caused by an unsupported GNU Radio version (it has to be 3.10) or by files that an older installation left behind.

If it does not help, open an issue on [GitHub](https://github.com/ptrkrysik/gr-gsm/issues) or ask on the mailing list (see below). To save time, please provide the full information that helps to reproduce the problem. At least:
- the operating system with its version,
- how gr-gsm and its dependencies were installed (from the distribution's repository, built from source),
- the version of GNU Radio (`gnuradio-config-info --version`),
- the **complete** output of the failing command.

## Which systems are supported?

See the table on the page [Installation](Installation). In short: Ubuntu 22.04, 24.04 and 26.04 and Debian 12 and 13, with the GNU Radio 3.10 of the distribution. GNU Radio 3.9 and older and 3.11 are not supported.

## The scanner or the live monitor shows nothing

1. Check that the dongle works (`rtl_test`) and that no other program uses it, see [RTL-SDR setup and calibration](RTL-SDR-setup-and-calibration).
2. Measure the frequency error of the dongle with `kal` and pass it with `-p`. A receiver with an error of tens of ppm that is not corrected does not synchronise.
3. Check the antenna and the gain (`-g`). GSM900 base stations are weak indoors.
4. Make sure that your dongle can tune the band. The R820T tuner cannot receive 1800 MHz (DCS).
5. A line of `O` characters on the console means overruns: the computer cannot process the data fast enough.

## How do I get decoded messages into Wireshark?

The programs send them as GSMTAP over UDP to port 4729 on the local machine. Start `sudo wireshark -k -f udp -Y gsmtap -i lo` and then a program, see [Usage](Usage).

## Where do I ask questions?

Bugs and feature requests go to the [GitHub issues](https://github.com/ptrkrysik/gr-gsm/issues). General questions about the usage can also be asked on the mailing list gr-gsm@googlegroups.com (https://groups.google.com/g/gr-gsm). The list is moderated because of spam: new members have to be approved and the first messages of a new member are reviewed, so an answer may take some time.
