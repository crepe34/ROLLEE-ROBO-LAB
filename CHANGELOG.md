# Changelog

## 1.0.0-beta.2

The first public beta of ROLLEE. (1.0.0-beta.1 was a test build under the old name, DOWEE, and was never published. Everything in it is in this release too: see its notes below.)

**DOWEE is now ROLLEE.** The app is called ROLLEE and the robot is Rollee. Saved programs, blocks, settings and classes keep working, and the desktop app brings its classes over from the old DOWEE folder the first time it starts.

**New**
- **A new Rollee body.** Every Rollee is now a 10 × 10 cm robot, the size of a mini-sumo robot, built from standard parts: an Arduino Nano, a TB6612FNG motor driver and two N20 gear motors. Each playground gives Rollee the parts it needs:
  - **Line Rollee** has the 5-sensor line array;
  - **Sumo Rollee** has a wedge, silicone tyres, 2 edge sensors and 3 opponent sensors, and fights on a real 77 cm mini-sumo ring;
  - **Explorer Rollee** has 3 ultrasonic sensors (left, front and right);
  - **RC Rollee** and **Lab Rollee** use the base robot.
- **The Arduino basics course.** Six steps in the Test lab in which every student writes one program: blink the LED, count to 10 on the Serial monitor, make the motors move with `drive()`, drive exactly 1 metre, turn 90°, and blink while driving with `millis()`, like Arduino's own Blink Without Delay example. It replaces the old "Blink the LED", "Drive exactly 1 metre" and "Turn 90 degrees" lessons (saved progress and class plans open the new steps).
- **The sumo course.** The Sumo playground is open, with an 8-step course in which every student builds one sumo program: stop inside the ring, see the edge, stay in the ring, find the opponent (with the 5-second rule), charge, watch your sides, dodge a stronger robot's charge, and pick a strategy for each opponent.
- **Sumo strategy opponents.** Four opponents each play a real mini-sumo strategy: the **Rusher** lunges and charges, the **Circler** patrols the ring, the **Flanker** swings out and hits you from the side, and the **Dodger** sidesteps your charge. Each one is an Arduino program running on a Sumo Rollee like yours: **Its code** (next to the opponent menu) shows it, and all four are in the Sumo examples, in Code and in Blocks.
- **Every course speaks blocks.** In Blocks mode, every step of the Arduino basics, line following and sumo courses explains itself with the blocks' own names ("set motors left … right …", "line sensor number …", "every … ms", "edge sensor left"), with questions about blocks instead of code.
- **Load a course plan.** The dashboard's "Load the line follower seminar" button is now **Load a course plan**: pick Arduino basics, Line following or Sumo, and the class plan gets the course's steps in order, then its extra challenges, each with a "Talk about it" question.
- **Every sensor in the Robot tab.** The Sensors & pins panel shows live cards for the opponent sensors (a light for each, HIGH or LOW) and the ultrasonic sensors (a distance bar for each), as well as the line or edge sensors.
- **Start programming picks up where you are.** The button on Meet Rollee opens your next step: the teacher's next activity in a class, otherwise the next step of the playground's course.

**Changed**
- **The line follower course has 8 steps.** The "Find a lost line" step is gone, so the course sticks to the core ideas: calibration, the line position, P and D. The last step races on **Super wiggly**, a new expert track (wavy zig-zags, hairpin bends and two crossings) that replaces Sharp turns. The PID sample has no lost-line search any more either.
- **Simpler course code for beginners.** Every course step's program uses plain `if` / `else` with braces, the sumo program is one `if / else if / else` chain, and line Step 3 explains why each sensor reading becomes 1 or 0. The finished programs keep no unused variables, and sumo Step 8 names its strategies `ATTACK` and `DODGE`.
- The motor driver's pins use the board's own names: `PWMA`, `AIN1`, `AIN2`, `PWMB`, `BIN1`, `BIN2`, and the new `STBY`, which must be HIGH to switch the driver on.
- The line follower course and the PID sample are re-tuned for the new body (Kp 80), with new goal times.
- The "How the PID formula works" explainer in the course covers only P and D. The I part and the worked-out table stay in the Advanced PID lessons, and Advanced PID 4 now shows that reading shades of grey makes Rollee faster.
- Sumo comes right after Line following on the Lessons page, in the playground tabs and in the course plans menu.
- Meet Rollee, the Wiring tab and the Sensors panel show the parts of the current playground's Rollee.

## 1.0.0-beta.1 (test build, not published)

The first public beta of ROLLEE, the virtual Arduino robot lab for classrooms.

**New**
- **Windows desktop app.** Install ROLLEE and start a class from the Start menu:
  - the teacher dashboard opens in its own window, and students join from any browser on the same Wi-Fi;
  - closing the window asks before stopping the class;
  - class data is kept in `%APPDATA%\ROLLEE`.
- **Line follower course.** Steps in which every student builds one program, from an empty sketch to a PID racer:
  - motors, sensors, a first follower, calibration, the line position, P, D, the lost-line search, then tuning and racing;
  - each step continues the student's own code, in Code or in Blocks;
  - **Catch up** loads a working version of the step before, and the teacher can turn it off.
- **Line follower seminar plan.** One click loads a half-day plan with a discussion question for each activity ("Talk about it"). Plus **Big arena** for the projector (View menu or F).
- **Feedback without an account:** teachers and solo users send feedback with a short form. GitHub stays available for people with an account.
- **Feedback button** (💬):
  - students send feedback to their teacher;
  - teachers see it in the new **Feedback** tab and can pass it on to GitHub with one click.
- **Security hardening** of the classroom server:
  - only ROLLEE's own pages can send commands (Host, Origin and JSON checks);
  - PIN guessing limits, connection limits and timeouts;
  - protective headers, and save errors shown on the dashboard.
  
  See SECURITY.md.

**Also in this beta**
- Six playgrounds: Line following, RC race, Robot soccer, Sumo, Obstacle room and Test lab. Plus Blocks mode with a block for every Arduino function, PRIMM lessons, missions, fix-the-bug challenges and Advanced PID.
- Classroom mode: join by link or QR code, lesson plans, live roster, raised hands, handouts, lock, results with CSV export, battles, several classes and PINs.

**Coming soon** (the playgrounds work, but their lessons are being written):
- Sumo, Obstacle room, RC race and Robot soccer show as **Coming soon** to students.
  - The teacher can open them, and can let a class preview them in Settings.
  - Solo users can choose **Try the preview**.
- Each will get a step-by-step course like the line follower's. See the [roadmap](https://github.com/crepe34/ROLLEE-ROBO-LAB/issues?q=is%3Aissue+label%3Aroadmap).

**Known limits**
- Windows only for the desktop app. On macOS and Linux, run the classroom with Node.js: unzip `ROLLEE-server-v1.0.0-beta.1.zip` and type `npm start` (see the README).
- The installer is not code-signed: Windows SmartScreen asks you to confirm the first time.
