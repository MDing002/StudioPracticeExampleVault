## **Early December | Interactive System and Exhibition Preparation**

I decided on the final exhibition format of OVERWOUND, developing it into an interactive audiovisual installation.

When no audience is present, the black-and-white stripes maintain a relatively stable and regular movement, while the piano sound remains calm. When an audience member approaches the installation, the camera detects their body through MediaPipe, triggering changes in both sound and visuals.

The longer the audience stays in front of the installation, the more distorted the black-and-white stripes become, while the sound becomes increasingly tense and unstable. When the audience leaves, both sound and visuals gradually return to their initial state.

For the technical implementation, I used TouchDesigner for body detection and real-time visual generation. Interaction data is transmitted to Max/MSP through OSC, allowing changes in sound and visuals to remain synchronised.

I designed the presence of the audience as a form of external disturbance. By simply approaching the installation and remaining in front of it, the audience can disrupt the original audiovisual order. Through this interaction, I wanted to explore how external disturbances affect perception and emotional states, and how psychological tension gradually accumulates over time.

This interactive approach continues my initial exploration of personal experiences and attempts to translate abstract psychological feelings into tangible sensory experiences.

I then began testing the camera detection range, the distance between the audience and the installation, interaction trigger conditions, audiovisual synchronisation, and the spatial arrangement of the projection and sound equipment in preparation for the WIP Show.
![Pasted image 20261220181747.png](../../Pasted%20image%2020261220181747.png)
**Figure 1.** Installation setup process for OVERWOUND, including the projector, speakers and spatial arrangement.
![Pasted image 20261220181754.png](../../Pasted%20image%2020261220181754.png)
**Figure 2.** Audience interaction with OVERWOUND during the WIP Show, experiencing real-time audiovisual changes.