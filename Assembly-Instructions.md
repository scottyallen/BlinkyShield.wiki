# Blinky Shield Instructions

## Intro

[money shot of board]
[short video of cool animations]

Explanation of what it is and why it's cool.

How long you should expect it to take

## Parts

What'd you get - make sure it's all there

## What tools/supplies do you need?

[shot of my supplies]

  - soldering iron
  - sponge to clean soldering iron
  - flux core solder
  - arduino uno and cable
  - snips

  Optional:
  - desoldering pump
  - solder braid
  - multimeter (cheap one is fine)
  - board holder (panavise)
  - loupe

## How to solder

  [photo and Link to Mitch's comic book]

## Soldering the LEDs

  First, you need to figure out which sides of the board are which.
  The top of the board says Blinky Shield on it, and has the outlines of the leds.
  The bottom says "Solder all the things!"
  [shot of solder all the things meme with link to hyperbole and half]

  [photos of each side of the board]

  You'll put the LEDs on top of the board, and solder the legs on the bottom.

  Next, have a quick look at one of the LEDs.
  It has two long legs and two short legs.
  It also has a flat side on the plastic.
  Direction matters with LEDs.
  If you put them in the wrong direction, they won't light up.
  I've also had problems with some in the past burning out or cracking when inserted backwards, but the ones I'm currently using shouldn't do that.
  So - make sure to check the direction - it's really important!

  [photo showing short and long legs and flat side]

  The correct direction to insert the LEDs is so that the flat side of the plastic matches the flat side on the LED outline on the top of the board.
  The flat side should also be the same side as the longer legs.

  [closeup shot of the board with an LED almost all the way inserted, so you can see the outline and the flat side matching]

  You may notice that the holes don't totally line up with the legs of the led.
  I spread the holes apart intentionally to make it easier to solder.
  The first version I made had them lined up perfectly, but it was really easy to have solder jump from one leg to another and create a short.
  This just means you have to work a bit harder to insert the leds the first time, but the soldering is much easier.

  So, go ahead and insert some LEDs into the board.Start at LED 1, and work your way down to LED 10.
  I like to place one row of leds, before I start to solder them.
  Double check you're inserting them the right direction as you go.
  [photo of one led placed]
  When you place them, push down to get the bottom of the led as close to the board as possible (you may have to use a reasonable amount of pressure).
  [photo of full row placed]

  Once you have the first row placed, I like to go through and make sure they're all as straight as possible.
  First, I solder one leg on each LED.
  [photo of 1 leg soldered on each LED]
  Then, I go along and reheat each leg with my soldering iron until the solder melts, while pushing down on the led, checking it's as straight vertical as possible.
  [1 or 2 photos of this in action]

  Finally, go back and solder all the remaining legs on each of the leds
  - [closeup of 1 led fully soldered]
  - [photo of full row fully soldered]

  Lastly, I like to check I didn't make any mistakes before I move onto the next row.
  Recheck the LEDs are the correct direction.
  Then check your soldering, looking for anywhere where the solder jumped from one leg to the other, or one pad to the other.
  [photo of what a solder bridge looks like]
  You can do this with your bare eye, or a cheap magnifying glass or jewelers loupe if you prefer.

  If everything looks good, use your snips to cut the excess length off the legs, just above the solder.

  You can also check for shorts using a multimeter.
  I usually do this after I've cut the legs, since the long legs can sometimes touch causing shorts.
  Set your multimeter to measure resistance (ohms or the [ohms] symbol).
  Choose an led position on the board that you haven't put an led in yet.
  Put the multimeter probes in the middle two holes, which are the power and ground holes.
  [photo of using a multimeter to check for shorts]
  Check the resistance - it should be between TODO and TODO.
  If it's zero, then you have a short somewhere, probably between the middle two legs of an LED.
  This is where I've had problems with shorts most commonly, and is the hardest problem to diagnose once you have the board completed.
  So, if you have a multimeter, it pays to use it to check for shorts after soldering each row.

  If everything looks good with your first row, go ahead and move on to the next row, until you've filled all the positions.
  Don't worry if you have a few extra LEDs - I usually include a few spares just in case you break or lose one.


  When you're done, your shield should look like this:

  [photo of board with fully placed LEDs]

##  How to fix a solder bridge if you create one

  If you created a short when you were soldering, don't worry, it's easy to fix!  You'll need either some solder wick, or a desoldering pump.
  TODO - instructions on how to use each
  - [photo of using solder wick]
  - [photo of using solder pump]

## Soldering the headers

  Once you've soldered all the LEDs, it's time to add the headers to connect the shield to your arduino.
  You have two choices - stackable headers that allow you plug in other things to your arduino while you're using your Blinky Shield, and headers that aren't stackable, but are small and nonintrusive.
  If you just want to program animations on the LEDs, then you can use the nonstackable headers.
  If you want to use switches or other sensors with your Blinky Shield, then it's probably better to use the stackable headers.

  [closeup of stackable headers]
  [closeup of nonstackable headers]

  This is what the Blinky Shield looks like with stackable headers
  - [photo of board with stackable headers]

  And this is what the Blinky Shield looks like with nonstackable headers
  - [photo of board with nonstackable headers]

  ### Soldering the nonstackable headers
    I've found the easiest way to get the headers straight and make sure they line up with your arduino is to insert them into the arduion first, and then put the shield on top to solder it.
    This makes sure they're already in the right place and straight before you solder anything.
    The long end goes down in to the arduino, and the short end sticks up through the shield with the LEDs facing up.
    [photo of them in the arduino without the board]
    [photo of them in the arduino with the board]
    Next, solder 2 pins per header.
    Try not to keep your soldering iron on the pin too long, or you risk heating it up too much and melting the plastic on the header.
    [photo of 2 pins soldered]
    Once you've soldered 2 pins per header, pull the shield out of the arduino and solder the rest.
    [photo of it completed]

  ### Soldering stackable headers
    - TODO
 
## Programming your arduino

 Ok - now it's time to getting your arduino talking to your computer, and program some animations.

 First, you need to download and setup the Arduino Software (IDE).
 There's a great Getting Started guide on the Arduino site for each major platform:

   https://www.arduino.cc/en/Guide/Windows
   https://www.arduino.cc/en/Guide/MacOSX
   http://playground.arduino.cc/Learning/Linux

 Follow the Getting Started guide first, before plugging your Blinky Shield into your arduino, and make sure you can get the blink example to work.
 This makes sure your computer can talk to your arduino.

 Once you've got that working, then you need to download the Blinky Shield library.
 [link to download library]
 Once you've downloaded it, you need to unzip it, and copy it to your Arduino libraries folder.

 On Windows, this is: TODO
 On Mac, this is: TODO
 On Linux, this is: TODO

 Restart the Arduino software.

 Finally - you're ready to load your first example animation!  Go to the menu and click File > Sketchbook > libraries > BlinkyShield > Rainbow
 This will open one of the example animations.
 Plug the BlinkyShield into your arduino, and the arduino into the computer.
 Shield your eyes - it lights up really bright blue when you first plug it in.
 This is normal
 Click the upload button to upload the animation to the arduino.
 Hopefully, you'll see an awesome rotating rainbow animation.
 From here, you can modify the code for this animation, or load other examples from the File > Sketchbook > libraries > BlinkyShield menu

## Troubleshooting

If you're having problems getting your shield to light up, don't worry - it's probably easy to fix!

Here are some common problems:

* I get errors when I try to program the arduino
  Try testing the arduino by itself with the blinkyshield unplugged.
  Can you load the Blink example from the arduino standard examples (in the File > Examples menu)?
  If you can't, check out the (Arduino troubleshooting guide)[https://www.arduino.cc/en/Guide/Troubleshooting] on the Arduino site.

* my computer says my USB port is drawing too much power
  This is generally caused by one of two things.
  If you wrote your own animation that's really, really bright, then the leds could be trying to draw more power than the USB port can support.
  If this is the case, you can either use setBrightness in your setup() method to make your animation less bright, or you can hook up an external power supply to your Blinky Shield.
  If you're still getting this error with one of the example animations in the Blinky Shield library, then you probably have a short.
  Go back and check each of the solder joints for each of the leds.
  Look for anywhere that solder jumps between two legs or two pads, particularly the middle two legs of each led (they're the power and ground legs).

* None of my leds light up.
  If the LEDs don't light up when you plug in your arduino, you might have several problems.
  First, check all the leds are facing the right direction.
  If they aren't, desolder them and turn them around the right way.
  Second, check all your solder joints.
  Are there any shorts?
  Are there any unsoldered pins?
  In particular, look at LED1.
  The LEDs are chained together, and LED1 is the one that connects directly to the data pin on the arduino.

* Some of my leds light up, but others don't
  Usually this, is caused by a short or an unsoldered data pin.
  Check the solder joints right around the first LED to not light up.
  The LEDs are numbered in rows.
  The top row has LED1 and LED10 labeled.
  LED11 is below LED1.

## External power (optional)

  You have the option to use external power with your Blinky Shield.
  If you do, it will allow you to run your LEDs at full, blinding brightness.
  No joke - they're really, really bright.
  If you prefer to use your Blinky Shield without sunglasses, then you probably don't need external power.
  Just use setBrightness in your setup() method to lower the overall brightness.
  I've found that TODO is a reasonable maximum, but I often set it to 32 for a good mix of good, bright colors while not killing my eyes.

  If you do want to hook up external power, it's pretty straightforward.
  First, take a knife and cut the little trace in the Ext Power section on the top of the board.
  [closeup photo of intact trace showing which one]
  [Action shot of cutting trace]
  This disconnects the power from the arduino.
  If you don't do this, you could hurt your arduino when you hook up the external power.
  If you ever want to stop using external power, you can put a little glob of solder across the gap you cut.
  [closeup photo of cut trace]

  Next, solder on the terminal block.
  [board shot of mounted terminal block]

  Then, hook up the wires to your external power source.
  It should be 5v and TODO amps.
  The positive and negative sides are marked on the board.
  Make sure you double check the polarity - if you wire it backwards you could fry your Blinky Shield and/or your arduino!
  [shot of hooked up wires]

  Plug in your external power with the Blinky Shield unplugged from the arduino.
  It should light up bright blue.
  If it doesn't, unplug it and double check your wiring.

## How to chain multiple together (optional)
  If you have multiple Blinky Shields, you can chain them together.
  Simply cut the trace near the hole labeled DI on the second board, and then wire DI on the second board to DO on the first board.
  If you ever want to use your shields independantly in the future, you can put a little glob of solder across the gap you cut.