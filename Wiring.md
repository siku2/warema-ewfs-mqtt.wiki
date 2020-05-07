The program expects a WAREMA EWFS remote control with 8 channels.
The number of channels is hard-coded, if you would like to operate a single-channel remote control please [open an issue].  
This page goes over how to wire some of the remote controls (or "hand-held transmitter" as they call it) offered by WAREMA.

The following functionality is expected of the remote control:
- shutter up
- shutter stop
- shutter down
- next shutter
- previous shutter

It could work without the stop button but that isn't implemented. If you would like to see this added, don't hesitate to [open an issue].

You need a transistor (any old NPN transistor does the trick) for each button, that makes 5 transistors in total.

## EWFS Timer 8K

<p align="center">
<img 
  alt="EWFS Timer 8K"
  src="https://user-images.githubusercontent.com/16530283/80616742-8e1d1780-8a41-11ea-879e-9d66724669c4.png"
  width="256px"
/>
</p>

As the name implies, this controller does a bit more than just controlling the shutters. It's a timer that automatically rolls your shutters up or down at given times. Incredibly fancy...

> I can only assume that the "8K" in the name stands for the price because my gosh are all of these things overpriced...

The method shown here still fits in the original box and uses the hole which is already in place on the back of the box for the cables which go to the microcontroller.
Additionally the device is powered by two [AA batteries](https://en.wikipedia.org/wiki/AA_battery) in series (which gives it 3 volts). This means it can be powered by the microcontroller's power circuit.
To do that just connect the positive and neutral to the `3V3` and `GND` pins respectively.

Let's get to the wiring.
When you open up the device you are greeted with the following view.

<p align="center">
<img 
  alt="Board Front"
  src="https://user-images.githubusercontent.com/16530283/80635248-efea7b00-8a5b-11ea-8f95-5ebff6873d69.png"
  width="400px"
/>
<br/>
*Front view of the board*
</p>

This image shows the various buttons which need to be connected.
The pads are coloured with their polarity.
Additionally there are red and black dots which depict the places where I chose to solder the transistors to.

All the red (positive) pads are connected to each other.
You could use one of them to power each button if you wanted.
In this case, due to the space constraints, it made more sense to solder the transistors directly onto the board.

If you want the device to remain usable or you want to reuse the original case you need to do the wiring on the back of the board:

<p align="center">
<img 
  alt="Board Back"
  src="https://user-images.githubusercontent.com/16530283/80636278-7ce20400-8a5d-11ea-97d2-87ca078d149a.png"
  width="400px"
/>
<br/>
*Back view of the board with all the wiring*
</p>

This image again shows red and black dots where the transistor legs are soldered.
There are holes where you can push the transistor's legs through and after soldering them you can just cut the remainder on the other end.
You may have to file the legs and or holes a bit in order for them to fit.

> In the picture some of the transistors are connected incorrectly (Reversed emitter and collector). This is a mistake but it didn't affect the functionality so it wasn't changed.
> Also you might notice that the cable for the "shutter stop" button isn't in the heat shrink. That's because I didn't think to add it until the second iteration.
> It turns out having the ability to stop explicitly (as opposed to pressing the button for the opposing direction) makes things a lot easier.

Sorry for the poor colour-coding. I ran out of all other colours.

The red and black cables are used to give power to the board. My tests showed that it's necessary to power the whole board, you can't just power the buttons.
It should be possible to reverse this and instead use the batteries to power the microcontroller too, but in my case I wanted to do it this way so I don't have to change batteries all the time.

After you've soldered all the transistors and the power cables you can pull them through the hole on the back of the case. You might want to use heat shrink to keep it nice and tidy.
You can close it up, hook it up to the microcontroller and test it. 

## EWFS Hand-held transmitter

<p align="center">
<img 
  alt="EWFS Hand-held transmitter"
  src="https://user-images.githubusercontent.com/16530283/81336930-7598a700-90aa-11ea-9c6d-c0893ed4004e.png"
  width="256px"
/>
</p>

This one is very straightforward with the downside that it's very hard to solder to.
However, it is actually possible to fit everything in and still be able to close the back.

<p align="center">
<img 
  alt="Board Front"
  src="https://user-images.githubusercontent.com/16530283/81338462-f658a280-90ac-11ea-930b-6ff4791c609e.png"
  width="512px"
/>
<br/>
*Front view of the board*
</p>

<p align="center">
<img 
  alt="Board Back"
  src="https://user-images.githubusercontent.com/16530283/81337457-4cc4e180-90ab-11ea-8e7f-fb4a93188b42.png"
  width="512px"
/>
<br/>
*Back view of the board with all the wiring*
</p>

It's gonna be really hard to read anything from that... But at least there's a picture.
Use a Voltmeter to make sure you got the correct points. 

## Other transmitters
<img 
  alt="EWFS Wall Transmitter"
  src="https://user-images.githubusercontent.com/16530283/80616934-c58bc400-8a41-11ea-9a19-ea09838acc81.png"
  width="150px"
  align="right"
/>
<p>
WAREMA offers many remote controls most of which are not in my possession.
It seems that all of the boards are very similar though so you should be able to extrapolate from the ones that are documented here.

The idea is fairly straightforward:
Open up the device, identify the buttons on the board, and connect transistor to the two terminals of each one.
The biggest issue is locating a suitable spot to solder the transistor to.

The buttons in the devices I have seen all share the same positive pole which means you could use the same one for all the buttons.
If you want to do this you should use a Voltmeter to determine the polarity for each button because some of them are reversed (see the "shutter down" button on the [EWFS Timer 8K](#ewfs-timer-8k)).

If you need any help with the wiring I encourage you to [open an issue] so we can figure it out.
</p>

[open an issue]: https://github.com/siku2/warema-ewfs-mqtt/issues/new "Open a new issue"