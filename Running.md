## First Steps – Configure Running Environment

Install Ubuntu (tested on Ubuntu 24.04)  if you haven't done so. Then:

1. Install git

   ```bash
   sudo apt install git
   ```

2. Clone the repository:

   ```
   git clone --recurse-submodules https://github.com/DiogoSaraiva/blossom-lasige-research
   ```

3. Install system requirements:

   ```
   sudo bash install_reqs.sh
   ```
   
4. Install Python 3.11 (with pyenv for instance) and create a virtualenv

   ```bash
   curl https://pyenv.run | bash
   source ~\.bahsrc
   pyenv install 3.11
   pyenv virtualenv 3.11 blossom
   cd blossom-lasige-research
   pyenv local blossom
   ```

5. ###### Run the _whole thing_

   ```bash
   python start.py
   ```




## Preparing Hardware

1. Connect  **7.5V**  / 5 A power supply to servos power input

2. Connect USB2AX USB module to a available USB port on you computer.

   

## Settings things up

#### Base

- Study ID

  For each study case, change this ID.

- Mirroring

  Set this up if the laptop is facing the analyzed person or who analyses.

- Hardware

  Choose what device is your blossom

- Host 

  If you're running for first time, you are in a new network or your local IP address have been changed, click on `Get Current IP` 

- Output Directory

​	Where you want to save logs and recording

#### Gaze Tracking

Set the minimum values that are supposed to consider if analyzed person is looking left/right

#### Mimetic

- Motion Smooth

  Alpha Map for motion smoothness: 

  Bigger values - Less filtered and faster to respond; Smaller values - More filtered and slower to respond

- Send Rate

  How many times per second you want to send at max pose values to the robot

  - Send threshold

​	Minimum change to send values to the robot

- Target FPS

  How many frames per second you want to be analyzed by MediaPipe

#### Dancer

- Dancer Mode

  `Audio` - Will play and react to musics from music directory

​	`Mic` - Will listen to microphone and react to its sounds

- Analysis Interval

  Segment duration to analysis; Minimum time of each sequence

- Music Directory

  Where are the musics you want to play in `audio` mode

## Running

1. Click on `Start Pose Recognition` if you intend to use `mimetic` mode

2. Make your head neutral and click on `Calibrate Pose`

3. If needed, click on `Start Rec` to start recording

4. Choose each blossom mode, by selecting it with the drop-down menu and start each of them

5. Enjoy

   

#### Don't forget to click on reset blossom, if you intent to keep your blossom without use for a long period to avoid spring to be fatigued or simple close the window while blossoms are running