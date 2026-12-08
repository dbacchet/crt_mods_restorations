SONY KV-9PT60 S-Video Mod
==============================================

![image](game_jojo_4.JPG)

## Intro

A person asked me to add s-video on this very nice 9" sony TV.
The mod is very simple and I decided to make it a bit more interesting by adding auto-commute and removing the need of an external switch to select composite/s-video.
There is a white variant called 9PT50; the same mod can be done on that TV.

Info on this monitor can be found in the CRTDatabase page: [KV-9PT60](https://crtdatabase.com/crts/sony/sony-kv-9pt60)

Service manual can be found here: [manual](https://archive.org/download/manual_KV9PT50_SM_SONY_EN/KV9PT50_SM_SONY_EN.pdf)



## Theory

The electronics on this TV are very simple:

1. an internal switch (IC401) selects between the video signal from RF and composite
2. the signal is split into luma and chroma with some discrete logic
3. luma is fed to pin3 of IC301
4. chroma is fed to pin5 of IC301

So what we will have to do is to inject the properly terminated signals from s-video to pin3 (luma) and pin5 (chroma).

The only tricky part are the signal levels: looking at the datasheet of IC301 (CXA1464AS) the luma signal has to be 2Vpp, while the chroma is at standard levels. The TV performs the amplification of the input signal before the IC401 switch, using Q408 and Q401, and then attenuates the chroma at the needed level just before pin4 of IC301, usign a 470 Ohm resistor.

So what we have to do is:

- inject the luma signal before the amplification: the positive pin of C401 is a good place
- remove R360 (470 Ohm) and inject chroma to pin5 directly, through a 0.1 coupling capacitor

If you do the above you will have a TV that only use the s-video signal, with composite and RF permanently disabled.

To maintain also the original inputs, we can use a mechanical 2P2T switch or create a small circuit that is selecting the right input.
The following section shows my solution, using an internal CD4052 switch instead of an external mechanical one.

## Switchless mod

We want the TV to work like the following:

- when the "TV" input is selected the input signal is alwais coming from the RF modulator
- when the "Video" input is selected AND the s-video plug is **not** connected the TV will use composite
- when the "Video" input is selected AND the s-video plug is connected the TV will use s-video

This is the same behavior that other Sony TVs have, with s-video taking priority if the plug is connected.

To understand if we are in TV or Video mode we can use the signal to pin 9 and 10 of IC401: it's low (~0.2V) when the we are in Video mode and high (~5V) when in TV mode.

Some s-video connectors have an additional "detect" pin that is pulled to ground when the plug is connected; since I did not have a connector with the additional pin, I split the ground ring in 2, and put one half always to ground and use the other half a detect pin: when the connector is in, the 2 halves are connected and the detect pin is pulled to ground. You need to work with what you have...


The IC CD74HC4052 is a switch that can select 4 set of inputs using 2 control pins using the following function table:
![image](4052_table.png)

So to implement the logic above we will have to do:

- connect pin9 of IC401 to S1: this will let us use A2/B2 or A3/B3 
- connect chroma from the unpopulated R421 to B1, B2 and B3, through a 470 Ohm resistor
- connect the detect signal from the s-video plug to S0: this will let us use A0/B0 when the plug is connected and A1/B1 when not connected
- connect luma from s-video to A0 (at positive pin of C401), and chroma to B0; both terminated and through a coupling capacitor
- connect composite to A1, from the negative to the positive pin of C401, through a 220uF coupling capacitor

With the above, when S1 is high IC401 selects the TV input independently of what plug is connected, and the CD4051 restores the original chroma path through the external 470 Ohm resistor.
When S1 is low, S0 commutes between composite and s-video, injecting the right signals to IC301.

The circuit looks like this:

<!-- ![image](4052_pinout.png) -->
![image](switch_circuit.png)

The 5V supply can be taken from the RF modulator, in the pad marked JL60.

The following pictures show the wiring, the circuit on a breadboard and on the final board:

![image](chassis_bottom_wires.jpeg)
![image](breadboard.jpeg)
![image](mod_switch_board.jpeg)

and the final board wired and installed:

![image](mod_board_installed.jpeg)


### Input connector on the back

The input s-video connector can be mounted just above the existing component input, on the back panel.

![image](out_back.jpeg)

you can see how the outer ring is split in two, so we can detect when the plug is connected.

![image](board_and_svideo_connector.jpeg)


And with this we are done! 

## Pictures

Let's conclude with a few pictures showing the TV and the image quality:

![image](game_gg_1.JPG)
![image](game_gg_2.JPG)
![image](game_gg_3.JPG)
![image](game_gb_1.JPG)
![image](game_jojo_1.JPG)
![image](game_jojo_3_zoom.JPG)
![image](game_sfa3_2.png)
![image](sfa3_mid.gif)
