# ECE484 Final Individual Project

## Audio and On-Field Systems - Chris Lallo

### Introduction

My group and I implemented a version of pinball using a cardboard frame. Specifically, the theme of our game was based on the Celtic Football Club. This game involves several different embedded systems, but I developed the audio features and the on-field systems.

---

**Note:** All fabrication and physical design of the project was done by Blake Rile. My role involved programming of the entire system, prototyping the originally suggested system for hit detection (copper tape), and modeling various components (like microcontroller standoffs).

---

Below are images of the entire pinball game (left), as well as the underside of the play field (right). For a picture highlighting the relevant components of the design, see the [appendix](https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/wiki#detailed-underside-view).

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/810a6765-e1dd-4360-a01b-92ed8cbd95cb" height=35% width=35%>
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/a4c4c02a-a182-45f3-bc2d-9cc220de8f5c" height=35% width=35%>
</p>

---

### Audio

Throughout the game, several different sounds are played. When the user launches the ball into the goal, an announcer screams "GOAL!" When the ball strikes either the goalie or the defenders, the crowd makes a disappointed sound. Finally, when no game events are being fired, several different chants and songs from Celtics football games are played. This is achieved using a **DF Player Mini Audio Codec**, which reads MP3 files from a MicroSD card.

The DF Mini was attached to a 3 watt speaker via **SPK_1** and **SPK_2** and powered by 5 volts through **VCC**. It was then controlled serially through the **RX** and **TX** pins, which simply route to digital outputs on the Arduino Mega. Below is a pin layout (left) and an image (right) of this device.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/55139263-4036-47da-8a21-a0a613508aee">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/0ace3462-5a09-4dc8-984e-dceca84a0064">
</p>

---

### On-Field Systems

In addition to audio, I designed the on-field systems, including the programming of the movement of the defense (goalie and defenders), hit detection, and the overarching game system.

#### Game System

The design of the overarching game system consisted of communicating data between two Arduino Unos (which handle stepper motor logic) and an Arduino Mega (which handles game logic, hit detection, audio, and display).

As mentioned previously, the Arduino Mega plays specific sounds depending on which objects on the field are hit and plays songs otherwise. Additionally, if a goal is scored, the user earns 100 points and a goal. If the goalie is hit, the user loses 15 points. If the defenders are hit, the user loses 10 points. These changes are recorded on an I2C liquid crystal display (LCD), as shown in the image below.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/8e98eeb9-2e07-46d8-82e5-a5d922c99edc">
</p>

When the first goal is scored, the Arduino Mega sends a signal to the first Arduino Uno, handling the goalie's stepper motor. This signal tells the Arduino Uno to begin running the stepper motor and to raise the servo that the goalie is attached to when safe to do so. When the third goal is scored, the same process is applied to the second Arduino Uno, handling the defender's stepper motor and servo.

#### Movement of Defense

The movement of each set of defenders is controlled by a stepper motor, which runs a conveyor belt. The conveyor belt moves a servo with a wooden figure attached across the play field. The movement of the defense was achieved with the **AccelStepper** library, allowing for non-linear movement of the stepper motor, crucial for avoiding stalling. When initially prompted to move, the stepper motor slowly homes toward a safety switch, mounted on the rear of the play field. When this switch is activated, an interrupt triggers to set this as the new zero position. Next, the stepper runs a fixed number of steps to the end of its rail. Then, it returns to its previously-set zero position. Finally, the motor will slowly home in the same direction until the switch is activated again, allowing the process to repeat. By setting a new zero position every time the motor completes a cycle, any inaccuracies in the motor are avoided.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/blob/main/Media/Defense.gif">
</p>

#### Hit Detection

Hit detection was used on the play field to trigger events (audio, pop-ups, etc.). This system was implemented through the use of two perpendicular layers of copper tape. One layer was injected with 5 volts, while the other layer was attached to a digital input on the Arduino Mega through a 330 
Ω pull-down resistor. An interrupt was then attached to this pin, and a non-yielding debounce was applied to avoid triggering events multiple times per hit. When the metal ball came in contact with both layers of tape, the 5 volt signal flowed to the digital input for reading.

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/bc27814a-adad-4761-a211-2fe9530344fa">
</p>

---

### Struggles and Solutions

Throughout this project, there were several issues I faced, which were fairly difficult to solve.

#### Audio Codec - Missing or Poor Device Functionality

Despite beginning this project with no expectations of struggling with audio, the DF Player Mini Audio Codec came with some issues. While having a somewhat exhaustive list of available commands, this device lacked the features it needed to be truly useful. For example, the DF Mini has no **isPlaying** function, allowing the developer to know if the device is currently playing or not. Instead, it has a status register, which gives data too unreliable for detecting its actual status.

As a result, the best way to wait for a track to finish playing is simply to know the track length and yield until that time has elapsed. In this case, the Arduino Mega was not able to be yielded, as it was responsible for systems besides audio. Thus, I utilized non-yielding debounces throughout my programs - considerably more complicated than being able to read a status register.

#### Hit Detection with Copper Tape - Improving Accuracy

Despite being a fairly straightforward idea, capturing contact with the copper tape method became an issue. In the prototyping stage, it was quickly apparent that a pull-down resistor was necessary for clearly discerning between logic HIGHs and LOWs. After implementing this design in this stage, it seemed the system was working. Upon implementing it into the entire design, however, it was quite inaccurate in detecting hits. I eventually came to the conclusion that the ball needed to be held in contact with both pieces of tape for more time. This was accomplished by thickening the layers and adding buffers beneath them, allowing for the absorption of impact.

---

### Video Demonstration

A short video demonstrating the aforementioned features can be found [here](https://www.youtube.com/shorts/AGOSfGL_rGc)

---

### Appendix

#### Detailed Underside View

<p align="center">
<img src="https://github.com/ChrisLalloMiami/ECE484-Final-Individual-Project/assets/118037135/9d094523-cb6b-4928-8444-dfea3a7c7979"
</p>

---

### References

* [DF Player Mini Documentation](https://wiki.dfrobot.com/DFPlayer_Mini_SKU_DFR0299)
* [AccelStepper Documentation](https://www.airspayce.com/mikem/arduino/AccelStepper/)
* [I2C LCD Library](https://github.com/johnrickman/LiquidCrystal_I2C)
