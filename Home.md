**## Welcome to the proton-pack wiki!**

--> _This Fork is new and not 100% complete._  <--

Huge thanks to [Zhephree](https://github.com/zhephree/proton-pack) and [Joeyoravec](https://github.com/joeyoravec/proton-pack)!!
This Wiki is designed for **BEGINNERS** but depending on what you come up with, or what you want to change, it can be as complicated as you want it to be. 
This entire project is estimated to cost less than $100.
***

## The parts:
* Raspi Zero - $5 [Raspi-Zero W](https://www.adafruit.com/product/3400) or what I actually used is a [Raspi 3 B (2 Gig)](https://www.adafruit.com/product/4292)
* 7 - blue LEDs
* 4 - red LEDs
* 1 - white 
* 7 - 440 resistors 
* 2 mini toggle switches 
* 1 battery pack 
* Bit of wire. (I cut the ends off a couple of CAT5 cables. )
* 2 [3D printed parts](https://www.thingiverse.com/thing:2839822) (not required but makes it easier and neater)
* [A proto board of some kind ](https://www.adafruit.com/product/801)
* Couple of USB cables 
***
![rp2_pinout](https://user-images.githubusercontent.com/113648459/190860738-8b3cc547-c6fc-4d1b-970e-d24cddfd855a.png)
<BR>
**It's important to note that any PIN mentioned, here or in the script, is referred to by its PIN number and _NOT_ the GPIO number!**

<table role="table">
<thead>
   <tr>
   <th>Signal</th>
   <th>Pin</th>
   <th>Pin</th>
   <th>Signal</th>
   </tr>
   </thead>
   <tbody>
   <tr>
   <td>3.3v</td><td>1</td><td>2</td><td>5v</td>
   </tr>
   <tr>
  <td>Cyclotron</td><td>3</td><td>4</td><td>5v</td>
   </tr>
   <tr>
   <td>Cyclotron</td>
   <td>5</td>
   <td>6</td>
   <td>GND</td>
   </tr>
   <tr>
   <td>Cyclotron</td>
   <td>7</td>
   <td>8</td>
   <td></td>
   </tr>
   <tr>
   <td>GND</td>
   <td>9</td>
   <td>10</td>
   <td></td>
   </tr>
   <tr>
   <td>Cyclotron</td>
   <td>11</td>
   <td>12</td>
   <td></td>
   </tr>
   <tr>
   <td>Fire button</td>
   <td>13</td>
   <td>14</td>
   <td>GND</td>
   </tr>
   <tr>
   <td>Theme</td>
   <td>15</td>
   <td>16</td>
   <td>Power Switch</td>
   </tr>
   <tr>
   <td>3.3v</td>
   <td>17</td>
   <td>18</td>
   <td>Fire LED</td>
  </tr>
   <tr>
   <td></td>
   <td>19</td>
   <td>20</td>
   <td></td>
   </tr>
   <tr>
   <td></td>
   <td>21</td>
   <td>22</td>
   <td></td>
   </tr>
   <tr>
   <td></td>
   <td>23</td>
   <td>24</td>
   <td>Thrower Power on LED</td>
   </tr>
   <tr>
   <td></td>
   <td>25</td>
   <td>26</td>
   <td></td>
   </tr>
   <tr>
   <td></td>
   <td>27</td>
   <td>28</td>
   <td></td>
   </tr>
   <tr>
   <td>Power Cell (TOP)</td>
   <td>29</td>
   <td>30</td>
   <td></td>
   </tr>
   <tr>
   <td>Power Cell</td>
   <td>31</td>
   <td>32</td>
   <td>Power Cell</td>
   </tr>
   <tr>
   <td>Power Cell</td>
   <td>33</td>
   <td>34</td>
   <td></td>
   </tr>
   <tr>
   <td></td>
   <td>35</td>
   <td>36</td>
   <td>Power Cell</td>
   </tr>
   <tr>
   <td>Power Cell</td>
   <td>37</td>
   <td>38</td>
   <td>Power Cell (Bottom)</td>
   </tr>
   <tr>
   <td></td>
   <td>39</td>
   <td>40</td>
   <td></td>
   </tr>
   </tbody>
   </table>

***
## Let's begin

# Prerequisites
Make sure you install the following:
`sudo apt-get install pygame
sudo apt-get install pip
pip install transitions`

So my goal for this project was to add new lights and sounds to the Spirit Halloween Proton-Pack for as little money as possible.
I happen to have all this stuff lying around from previous projects of mine. Use what works best for you. You can substitute any of the above needed parts with something different. With that being said, let's get started!

Below is an inside look of the pack opened up as well as the thrower. I added a different ribbon cable and other slight cosmetic stuff on the outside. To remove the backing, I just pried at it until it broke thew the cardboard. Using a washer and longer screw sounded easier to me that trying to peel the backing off and re-gluing it all back.  
![IMG_20220905_173911865](https://user-images.githubusercontent.com/113648459/190861104-6e3232ee-0a4a-4d8b-9701-71eaa447a3ee.jpg)

![IMG_20220908_210245986](https://user-images.githubusercontent.com/113648459/190861114-bb30a7b0-f4fd-4e08-83d4-85ecfe0dfccb.jpg)

You will have to add one more wire from the pack to the gun. This is where the CAT5 cables came into play. The opening into the gun body is really small, so don't use a larger diameter wire. I just had to twist the hose where it meets the gun to get it to come off. It has a little bit of glue and a staple holding in on.

I'm not going to get into what color wire to put where, but keep in mind this python script will use its own wire going to:
* Power on light
* Firing light 
* Firing button
* on/off toggle
* Ground

I tired the ground wires together for all of these in the thrower. 

I also cut out the vents in the top of the gun so the white LED would shine through it and went ahead and mounted my toggle.

![IMG_20220908_224701413](https://user-images.githubusercontent.com/113648459/190861476-976d3719-2156-4851-adc7-f651660e63a5.jpg)

I printed out 3D parts needed and painted to what I need. I removed the blue and white plastic screen in the power cell area and found a piece of thin but sturdy clear plastic. Remove all the existing hardware in the pack - but **keep the screws **

![IMG_20220908_224642669](https://user-images.githubusercontent.com/113648459/190861747-fbdd3560-733c-42ea-82d0-fec5aac0960c.jpg)

After a bit of hot glue was used to hold all the LEDs in place, it was time to wire all of them up. They too shared a ground. I found that a Jenga block I had fit perfect to fill the void left over in the power-cell area to keep it snug in place. 😆 


![IMG_20220910_200918157](https://user-images.githubusercontent.com/113648459/190862181-084434be-406f-449c-a231-dddb4c434aba.jpg)

Okay. So this is my final project after it was all said and done. Again, use what is best for you. This I feel was done very sloppy but whatever.
I used a USB cable to connect the battery to the pi. The charge cable for the battery I tucked into the area the old batter pack was in so I can just lift the Velcro flap and grab the charge cable. If you use the existing speaker that is in the pack. The sound will be very low. To solve this you have a few options - either get a audio amp to wire in to connect new speakers to, or use a small speaker with an AUX input that can be recharged so you can run it to the pi USB.

I also cut a USB charger in half to connect another toggle I mounted on the outside of the pack. One went to the pi charger port, the other to the battery. 

That's pretty much it. 
You should hear a sound when the script starts, letting you know it good to go. Hopefully you found this page helpful. Here is a look at my pack once it was all said and done. Good luck!

![IMG_20220911_190618009](https://user-images.githubusercontent.com/113648459/190862528-08bea5ce-839a-4ada-9bae-fde6eb6a79bb.jpg)

If you have questions, I don't mind trying to help you out. You can join our [Discord](https://discord.gg/HPFkxg7) (Ghostbusters Discord) and look for Mr. E 