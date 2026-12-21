For my second tutorial, I brought my Max/MSP patch to show Olivier how I had remixed Bach's piano piece using the Shepard Tone. I asked him how I could introduce more variation into the sound.

We discussed how to map the ambient sound level captured by a microphone to the pitch range. I set the microphone input range from −40 dB to 0 dB, with a maximum pitch range of ±2400 cents. When the environment was quiet, there was less variation in pitch. As the external sound became louder, the pitch range became wider. This was my first experiment with interaction.

We then discussed how to organise the different elements in my work, including the piano, the hospital door and other scenes related to my childhood memories. Olivier encouraged me to think about which elements I should keep and which I should remove. He asked me: What is the role of the audience in this work? Are they experiencing my childhood memories, or are they the ones interrupting the piano performance? Is interaction really important to this work?

I felt that defining the role of the audience might be the key to organising all the elements in my work. These questions also made me reconsider how I wanted to present the work.

Olivier also recommended Michael Haneke's film _The Piano Teacher_ (2001). He suggested that I explore the relationship between the piano teacher and the student to better understand the pressure and emotional changes I experienced as a piano student.

As the project developed, I eventually decided that the audience would take on the role of the person causing the disturbance. I changed the interaction from microphone-based sound detection to webcam-based body detection. I used MediaPipe in TouchDesigner to detect the audience's presence and sent the data to Max/MSP through OSC to control the blend between the original piano recording and the Shepard Tone, as well as the speed at which the pitch rises.

The audience does not need to make any sound or perform any deliberate movements. Their presence itself becomes a disturbance. The longer they stay in front of the installation, the more distorted the sound and visuals become.

After defining the role of the audience, I gradually removed specific narrative elements, such as the hospital door and footage of piano playing. I wanted to use abstract sound and visuals to communicate the psychological pressure and changes in perception that I experienced at the time.
![Pasted image 20261221184642.png](../../Pasted%20image%2020261221184642.png)
Figure 1. Further development of the Max/MSP patch, including pitch range control, disturbance intensity and OSC communication with TouchDesigner.
![Pasted image 20261221190012.png](../../Pasted%20image%2020261221190012.png)
Figure 2. Film still from _The Piano Teacher_ (2001), directed by Michael Haneke.