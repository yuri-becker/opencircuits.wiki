# Basic Components
## Source
![](http://i.imgur.com/mQXfXDV.png)

Sources constantly output HIGH or LOW, depending on what is selected in the context menu. 

## Square Function Generator
![](http://i.imgur.com/LXZnC0s.png)

Square function generators switch from HIGH to LOW and from LOW to HIGH in a frequency adjustable via the context menu. 

## LED
![](http://i.imgur.com/98sQxuG.png)

LEDs visualize HIGH-states.

## Push-Button
![](http://i.imgur.com/tKtazS7.png)

Push-buttons connect the output with the upper input or, if they are clicked on when the simulation is running, with the lower input.

## Switch
![](http://i.imgur.com/5zDxQ0v.png)

Switches connect the output with either the upper or the lower input, and can be toggled with clicking on it when the simulation is running.

# Logic Gates

## AND Gate (&)
![](http://i.imgur.com/upnfKtr.png)

AND gates will output HIGH only if they receive HIGH at every input.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 0|
| 0| 1 | 0|
| 1| 0 | 0|
| 1| 1 | 1|

## OR Gate (≥1)
![](http://i.imgur.com/hI4WcCr.png)

OR gates will output HIGH if they receive HIGH at one or more inputs.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 0|
| 0| 1 | 1|
| 1| 0 | 1|
| 1| 1 | 1|

## NOT Gate (!=1)
![](http://i.imgur.com/2sjtVQF.png)

NOT gates invert the input (HIGH becomes LOW, LOW becomes HIGH).

| A | Output |
|:--:|:--:|:--:|
| 0| 1|
| 1| 0|

## NAND Gate (!&)
![](http://i.imgur.com/j699vTl.png)

NAND gates will output LOW only if they receive HIGH at every input.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 1|
| 0| 1 | 1|
| 1| 0 | 1|
| 1| 1 | 0|

## NOR Gate (!≥1)
![](http://i.imgur.com/blkxIgh.png)

NOR gates will output HIGH only if they receive LOW at every input.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 1|
| 0| 1 | 0|
| 1| 0 | 0|
| 1| 1 | 0|

## XOR Gate (=1)
![](http://i.imgur.com/OBXNsuZ.png)

XOR gates will output HIGH only if they receive HIGH at exactly one input.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 0|
| 0| 1 | 1|
| 1| 0 | 1|
| 1| 1 | 0|

## XNOR Gate (!=1)
![](http://i.imgur.com/0xLxJbz.png)

XNOR gates will output HIGH only if they receive either HIGH or LOW at every input.

| A | B | Output |
|:--:|:--:|:--:|
| 0| 0 | 1|
| 0| 1 | 0|
| 1| 0 | 0|
| 1| 1 | 1| 

# Flip-Flops
## SR NOR latch
![](http://i.imgur.com/7wo0fNO.png)

A set-reset flip-flop constructed of two cross-coupled NOR gates. 
If S receives HIGH while R receives LOW, Q outputs HIGH and stays HIGH when S returns to LOW. 
If R receives HIGH while S receives LOW, Q outputs LOW and stays LOW when R returns to LOW. 
The state is maintained when both R and S receive LOW.

| S | R | Next Q |
|:--:|:--:|:--:|
| 0| 0 | Q ("hold state")|
| 0| 1 | 0 ("reset")|
| 1| 0 | 1 ("set")|
| 1| 1 | not allowed| 

## Gated SR NOR latch
![](http://i.imgur.com/YxG9gzV.png)

Adds a gate to the SR NOR latch.

| E | Behaviour |
|:--:|:--:|
| 0 | none (keep state) | 
| 1 | same as SR NOR latch |

## JK flip-flop
![](http://i.imgur.com/h4ocY4a.png)

Hybrid of SR latch and T flip-flop. It extends the SR flip-flop's behaviour by interpreting J=K=HIGH as a T flip-flop-like toggle command.

| J | K | Next Q |
|:--:|:--:|:--:|
| 0| 0 | Q ("hold state")|
| 0| 1 | 0 ("reset")|
| 1| 0 | 1 ("set")|
| 1| 1 | !Q ("toggle") | 

## Gated JK flip-flop
![](http://i.imgur.com/5f4bXeu.png)

Adds a gate to the JK flip-flop.

| E | Behaviour |
|:--:|:--:|
| 0 | none (keep state) | 
| 1 | same as JK flip-flop |

## T flip-flop
![](http://i.imgur.com/SkjkSLj.png)

If T receives HIGH, the flip-flop changes the output. If T receives LOW, the flip-flop holds the previous output.

| T | Q | Next Q |
|:--:|:--:|:--:|
| 0| 0 | 0 ("hold state")|
| 0| 1 | 1 ("hold state")|
| 1| 0 | 1 ("toggle")|
| 1| 1 | 0 ("toggle")| 

# Multiplexing
## Multiplexer
![](http://i.imgur.com/wo3FUq8.png)

With a multiplexer, one of the input signals can be forwarded to the output using the selection inputs at the bottom.

| Left sel | Right sel | Selected input |
|:--:|:--:|:--:|
| 0| 0 | A |
| 0| 1 | B |
| 1| 0 | C |
| 1| 1 | D | 

## Demultiplexer
![](http://i.imgur.com/OJy9xPn.png)

With a demultiplexer, which is basically the opposite of a multiplexer, the input can be forwarded to one of the outputs using the selection inputs at the bottom.

| Left sel | Right sel | Selected output|
|:--:|:--:|:--:|
| 0| 0 | A |
| 0| 1 | B |
| 1| 0 | C |
| 1| 1 | D | 

# Utils
## Label
![](http://i.imgur.com/3I8ffnC.png)

Labels are used to display text. The text can be changed using the context menu.