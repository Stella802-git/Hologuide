
## Day 1

Today I finally started with design (been feeling kinda lazy). 
Anyway I did the overall uh structure using 3 cylinders, 
then I tried to do the holographic projection design, 
turns out its not as easy as it sounds, I’m not done yet so I’ll continue later.

![](https://fabricate.hackclub-assets.com/c89d56474942e710eb098bebf26b90c9d3cfa90778b770392c5c2cddceacdd8e/image-png/IMG_0083.png)

Then I decided to design the electronics also not easy,
I couldn’t exactly design it myself using normal shapes since I don’t exactly remember how the parts look like, 
so I used AI generated parts, and I tried placing the generated parts into their 
place but I still have to work on dimensions.

![](https://fabricate.hackclub-assets.com/42c731fb557554ba2da7a171f23e45bc714a407e5eb9b470d7348bf1af4a6f54/image-png/IMG_0084.png)

And so now I’m taking a well deserved break.

**Total time: 1hr 24min**

## Day 2

So Hologuide’s main idea is literally the Holographic Design, 
and I thought I might have to clarify how I’m going to do that, 
because I’m definitely not making a real hologram…not yet.
Anyway here’s the Diagram, it’s an example diagram tho not my actual device.

![](https://fabricate.hackclub-assets.com/41c6e565d2e2d822bb80d583c72c1ed2af27f9abeed2be49cc782ffa04e67c22/image-jpeg/IMG_0088.jpeg)

I’ll explain every part. So first things first, there’s always an image source, 
the image source might be a phone or (for example in my case) an HDMI LCD or OLED. 
The image Source is like the holder of the image we’re trying to reflect (if that makes sense). 

![](https://fabricate.hackclub-assets.com/8ada3913a38ba37904f24cd38ffef88d83818ed1054daea4f004a645916312dc/image-jpeg/IMG_0092.jpeg)

Then we’ll need a screen Reflector, it’s a normal screen… in a way but if you position it at 
a certain angle (for example 45 degrees) it reflects the light from the image source 
in such a way that the image appears to be above the screen. 
So technically it’s an optical illusion 

![](https://fabricate.hackclub-assets.com/2d8f882b7fd3646fe9ed2a8a6a6974763d1f6d7bf73548fe752f236e2f305c56/image-jpeg/IMG_0089.jpeg)

So basically we’re just messing with light directions and our eyes 

For Hologuide this is the sequence we’ll use;

1. Raspberry Pi renders the avatar:
   The Pi creates the character animation, facial expressions and speaking movements.

2. HDMI sends the image to the Waveshare:
   The screen displays the character on a black background.

3. Acrylic reflects the image:
   The transparent reflector redirects the display's light towards the viewer.

4. The character appears to float:
   The viewer sees the reflected character apparently suspended above HoloGuide.

**Total time: 1hr 42mi**

## Day 3

First I’m going to start by apologizing for my terrible drawing,I’m not exactly the 
best technically artist in world and in my defense the pencil was picky. 
Anyway I decided to finish with all the diagrams and stuff before I continue with the design so 
today I designed Hologuide’s wiring diagram, 
it’s to show how the components will like work together and how they’re connected 
and it’s also going to help me once I start building it so I don’t get confused.

![](https://fabricate.hackclub-assets.com/b2d5b2e07b53390341b93e8bd36ff9683b6f2d2cd218406788f8a5bc33c69abe/image-jpeg/IMG_0099.jpeg)

So that’s the diagram, and again I’ll try to explain every part.

![](https://fabricate.hackclub-assets.com/ab347d9dbe7882463d4d359c1752a3fb553ea0fdbee2cbb074551e1f04f14dcc/image-jpeg/IMG_0100.jpeg)

This one is our image source like a screen, it’s where the projection image will be. 
The blue cable is the **Video Signal**, and the yellow cable is the **Touch and USB Data**.

![](https://fabricate.hackclub-assets.com/17beae0749386f5c31375f99e73c8ac68bd36471b926f7c42e4436cba75c4ad5/image-jpeg/IMG_0101.jpeg)

Next is the **Berry base Mini Speaker**, it’s like Hologuide’s voice, and our **Audio Output**

![](https://fabricate.hackclub-assets.com/306deb6e7c9cdc05fe5dea40cfa832d18a9263cafdbb5453dc789901805f2991/image-jpeg/IMG_0102.jpeg)

Then we have our power supply, this powers the Raspberry Pi, 
meaning without it well hologuide won’t even function.

![](https://fabricate.hackclub-assets.com/d1b5268db5e33504f70c2dfc2cef0d659ee0d8971966f273f3cca7a522ad4b43/image-jpeg/IMG_0103.jpeg)

Then there’s the storage card, it stores all of Hologuide’s data and probably past conversations.

![](https://fabricate.hackclub-assets.com/1be2b91fcc77d8046e2898c2f3555f81300fd3f7c8d42c2b43abc83b8cdc4792/image-jpeg/IMG_0104.jpeg)

And last but not least **Berry base mini Microphone** which is like Hologuide’s ear, 
well at least that’s how I call it. It’s also our **Audio input**

![](https://fabricate.hackclub-assets.com/8620bcc377b0bf36e36d02525358048e2cf5da82c82a7667bf18ad2a73c9182f/image-jpeg/IMG_0105.jpeg)

And this of course is our main computing system, 
the one that connects all the above components together **Raspberry Pi 4 model B**.
Any way thats it for my wiring diagram I hope it at least makes sense.

**Total time: 1hr 45min**


## Day 4

So today since I was feeling to lazy to continue designing, I decided to write my README and I really didn’t expect it to be that hard, turns out it IS that hard. Anyway I managed to write it and I also added a few essential files. I havent finished my BOM yet because there are still a few stuffs I need to account for and I might make more changes to my README in the future (hopefully not)

https://github.com/Stella802-git/Hologuide.git

That’s the link to my Repository 

![](https://fabricate.hackclub-assets.com/a0438d5d8710f3e5357ddda21bbab433e9bb1099a52db7ec7b48b1e7c9a37ba8/image-png/IMG_0109.png)
![](https://fabricate.hackclub-assets.com/d2a78dd61405739d25aa25bf6f99b45edb54b1b0d8da8ded7d75ea8413ef62ce/image-png/IMG_0110.png)
![](https://fabricate.hackclub-assets.com/dcf9b32bc715842d53ee6245d611e1d810e68303341d7663137b2e0fe75a5c63/image-png/IMG_0111.png)

**Total time: 3hrs 12min**


## Day 5

Today, I started with Hologuide’s Software. Well i already had an AI model i was working on, it was a rule-based intent classifier, so I pasted a copy of its code in my editor. My plan is to change the copy from a rule-based intent classifier to a neutral network that way it’s more efficient. It was a little annoying since im kinda new to that side of python but it’s fun seeing how dumb an AI model can be during training. I also made a 5min lapse video showing how my AI communicates at this point.

https://lapse.hackclub.com/timelapse/dW9E-FdLw4qK

My code also has a /teach command, whenever that command is entered, you can teach the AI a new sentence and its intent. Right now I’m trying to modify the code into a neutral network while keeping as much of the original code as possible.

This is an example of a conversation. In the lapse video there’s a sentence I taught Sparkle (the AI model’s name) and I ran the code again and used the same sentence and sparkly got the right intent. And to end the chat just ave to type quit.

![](https://fabricate.hackclub-assets.com/c1e91ce55ce2f16a2b794a762c18f8ef8ba055ec94a504d32290ebc9db242f7c/image-png/IMG_0112.png)

![](https://fabricate.hackclub-assets.com/2240b317ba8dbc3f237b1cb2254488e164336e4bfd1ce2f4377a37a74d8c699d/image-png/IMG_0113.png)

![](https://fabricate.hackclub-assets.com/f63ee4fe7ac3cd2389ebeb6bbc53c846a7f36dcc110eaca5431b7d41c6f41a81/image-png/IMG_0114.png)

So that’s it for now. I have 17 intents, a vocabulary list, a prediction system, word counts and the first layer of a neutral network.

**Total time: 4hrs 36min**



## Day 6

Today I continued with Sparkly’s Software, I finished the hidden layer and started working on the output layer. It was actually really interesting I mean I know python is in a way complicated and interesting but today i actually learned a few new things and I also used a python library (Numpy). Anyway I worked more on the hidden layer and since I was using so many new commands and stuff it was really confusing and it still is, but at least I got some knowledge out of it.

This one is actually part First layer and part second layer. Encoding the intents means giving all 17 intents and ID number, since the network literally works with numbers and not words.
![](https://fabricate.hackclub-assets.com/201c77f3bb8ec9f2b8721c9162f26430f4c9e8b7b4b52d637e8c2273ba33f5b5/image-png/IMG_0117.png)

So preparing the training data is basically just finding out how many unique works we have in all training sentences . Unique words like **terrible, good, help…**. Because in building the hidden layer we’re gonna need it.
![](https://fabricate.hackclub-assets.com/51822cd0e722129f89b642b035015f8c2c189d63da50d8758bbe2ae54dabb3fe/image-png/IMG_0118.png)

Then there’s the Hidden layer. The Hidden Layer literally does all the background calculations, like it has **weights** that control how strongly an input influences a neutron, and **biases** that add an adjustable value to the neutron’s calculation, shifting how easily it activates. That’s also where stuff like ReLU (Rectified Linear Unit) work. ReLU measures the input values so if the result is negative turn it to zero if not then keep it.
![](https://fabricate.hackclub-assets.com/ea1a527e2189e1343973a482d114a0059632a5ebb70f763e742c4fd1fcb61150/image-png/IMG_0119.png)

And this is the Output layer. The Output layer also does some calculations but not much, it takes the values from the hidden layer and compares it with the intents’ numbers IDs…… and well I’m still finding out more about how it actually works so……
![](https://fabricate.hackclub-assets.com/8fec386212cb9b46ae765e9ab402c83eaafbea2ade66207b984174d4a25a2503/image-png/IMG_0121.png)

Anyway that’s it for today. And honestly I really thought it be easier to build since I had tried it a few times but turns out what I did is completely different……and wayyy easier but this one is smarter… i think 

**Total time: 3hrs 30min**

