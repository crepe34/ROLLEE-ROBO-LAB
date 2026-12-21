# ROLLEE ROBO LAB

**ROLLEE: your virtual Arduino robot.** A robotics lab for the classroom. Students program **Rollee**, a virtual Arduino robot, using drag-and-drop **blocks** or **Arduino code**, and watch it drive on screen: following a line, racing, playing soccer, or pushing an opponent out of a sumo ring.

![ROLLEE: a virtual Arduino robot lab for your class. Students code a line-following robot with blocks or Arduino C.](https://raw.githubusercontent.com/crepe34/ROLLEE-ROBO-LAB/main/docs/images/banner.png)

- **For ages 9 to 15.** Younger students start with blocks; older ones write code.
- **No robots needed.** Every student gets their own robot on screen, so the whole class can practise at once.
- **No internet or accounts.** Your laptop hosts the class over the school Wi-Fi. Students only need a browser.

> **ROLLEE 1.0.0** is the first full release. Please tell us what you think with the 💬 button in ROLLEE.

## Get started (Windows)

1. **Download** `ROLLEE-Setup-1.0.0.exe` from the [Releases page](https://github.com/crepe34/ROLLEE-ROBO-LAB/releases).
2. **Install it.** Windows may say "Windows protected your PC", because the app isn't signed yet: press **More info → Run anyway**.
3. **Start ROLLEE** from the Start menu. Your teacher dashboard opens.
4. When Windows asks whether ROLLEE may use the network, tick **Private networks** and press **Allow**. Without this, students can't join.
5. Press **Show join screen**. Students scan the QR code, or type the link, on a laptop, tablet or phone on the same Wi-Fi, type their name, and they're in.

That's it. Your classes are saved on your laptop and come back next time. To stop the class, close the window (ROLLEE asks first).

### Using a Mac or Linux?

The desktop app is coming. Until then, you can run the classroom with [Node.js](https://nodejs.org) (version 18 or newer):

1. Download `ROLLEE-server-v1.0.0.zip` from the [Releases page](https://github.com/crepe34/ROLLEE-ROBO-LAB/releases) and unzip it.
2. Open a terminal in the `ROLLEE` folder and type `npm start`.
3. The teacher dashboard opens in your browser at `http://localhost:8080/teacher`. Leave the terminal open while you teach.

## What students do

![A student's PID line follower driving the Snake track, with its Arduino code beside it](https://raw.githubusercontent.com/crepe34/ROLLEE-ROBO-LAB/main/docs/images/line-follower.jpg)

- **Meet Rollee:** a picture of the robot and its parts (motors, sensors, Bluetooth), for the playground you are in.
- **Lessons:** each one goes *Predict → Run → Investigate → Modify → Make*. Students guess what will happen before they run anything.
- **The Arduino basics course:** six steps in which every student writes their first robot program: a blinking light, messages to the computer, the motors, driving exactly 1 metre, turning 90°, and doing two things at once with `millis()`.
- **The line follower course:** eight steps in which every student builds their own line-following robot program, from making the wheels turn to a fast, smooth racer that uses PID control.
  - Each step adds one new idea to the student's own program.
- **The sumo course:** eight steps from "stop inside the ring" to a sumo robot that watches its sides, dodges a stronger robot's charge, and picks its strategy for each opponent. Four opponents play real mini-sumo strategies, and students can read their code.
- **The RC car + soccer course:** nine steps in which every student writes the program inside a Bluetooth RC car: it listens to the phone, has a key for every move, speed levels, smooth driving, and a failsafe that stops the car when the signal is lost. Then they race the computer cars and play soccer against a computer striker.
  - **Catch up** helps anyone who falls behind.
- **Missions and stars, hints when stuck, and fix-the-bug challenges.**

![Blocks mode: a course step with its lesson, the blocks, and the real Arduino code they make](https://raw.githubusercontent.com/crepe34/ROLLEE-ROBO-LAB/main/docs/images/blocks.jpg)

*In Blocks mode, the real Arduino code is shown under the blocks.*

- **Real-robot behaviour:** motors need a push to start, batteries run down, and sensors aren't perfect. A "Competition day" world makes every robot a little different, just like real ones.

## What you can do as the teacher

![The teacher dashboard: a live class with each student's step, status and progress, and a raised hand](https://raw.githubusercontent.com/crepe34/ROLLEE-ROBO-LAB/main/docs/images/teacher-dashboard.jpg)

- **See everyone live:** who's online, what they're working on, raised hands, and whose program crashed.
- **Plan the lesson:** pick lessons, or **load a course plan** (Arduino basics, Line following, Sumo or RC car + soccer: every step in order, then the extra challenges, each with a discussion question). Lock the whole class to one activity when you're presenting.
- **Show it on the projector:** a big arena view, and students' programs racing or battling each other.
- **Results:** progress for every student, stars, and predictions they got right, with a download for your gradebook.
- **Settings:** which playgrounds the class can open, blocks for beginners or the full set, hints on or off, Catch up on or off, and a class PIN.
- **Feedback:** messages your students send with the 💬 button land in your **Feedback** tab.

## The robot

Rollee is a low-cost Arduino robot you can build for real. Every Rollee has the same 10 × 10 cm body (the size of a mini-sumo robot), and each playground adds the parts it needs:

| Part | What it does |
|---|---|
| Arduino Nano | The brain that runs the students' code |
| TB6612FNG motor driver + 2 N20 gear motors | The wheels (the driver's STBY pin, D4, switches it on) |
| HC-05 Bluetooth module (pins 0 and 1) | Remote control from a phone |
| **Line Rollee:** 5-channel IR line sensor (pins A0–A4) | Sees the black line |
| **Sumo Rollee:** a wedge, 2 edge sensors (A0, A1) and 3 opponent sensors (pins 2, 3, 12) | Stays in the ring and finds the opponent |
| **RC Rollee:** a front bumper | Races and plays soccer by remote control |

## Coming soon

ROLLEE 1.0 has five playgrounds, each with its own course: the **Test lab** (Arduino basics), **Line following**, **Sumo**, **RC race** and **Robot soccer**. Next:

| What | What's coming |
|---|---|
| Obstacle room | Explorer Rollee with 3 ultrasonic sensors: stop before walls, follow a wall, and find the goal in a maze |
| More parts | A servo, wheel encoders, a colour sensor and a gyro |
| Mac and Linux app | A desktop app like the Windows one |

Progress is tracked on the [roadmap](https://github.com/crepe34/ROLLEE-ROBO-LAB/issues?q=is%3Aissue+label%3Aroadmap).

## Feedback and help

- **In ROLLEE:** press 💬 at the top.
  - **Students** send their message to their teacher, not to the internet.
  - **Teachers** send theirs, or pass on a student's, with the **feedback form**. No account is needed.
- **On GitHub:** if you have a GitHub account, you can also [send feedback, report a problem, or suggest an idea](https://github.com/crepe34/ROLLEE-ROBO-LAB/issues/new/choose) here.
- **Privacy:** ROLLEE doesn't collect anything and doesn't send data anywhere. Student names and work stay on the teacher's laptop.

## Safety

ROLLEE is made for a school network. Only ROLLEE's own pages can control a class, students can't reach the teacher's controls, and the desktop app only shows your own class. [SECURITY.md](SECURITY.md) explains this in detail, and how to report a security problem privately.

---

Changes are listed in [CHANGELOG.md](CHANGELOG.md). ROLLEE uses [Blockly](https://github.com/google/blockly) and [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator): see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
