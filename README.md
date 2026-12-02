# Brett Smit - COMP120 Project 2 – Simon Says Arduino Memory Game

## Project Overview

For this project, we created an electronic Simon Says memory game using an Arduino Uno. The objective of the game is to memorize and repeat a sequence of lights displayed by two LEDs.

The game uses two LEDs (left and right), two corresponding push buttons, and a piezo speaker to provide audio feedback. Each round introduces one additional random light to the sequence, making the game progressively more challenging.

The program is written in C++ using the Arduino programming environment.

## Components Used

- Arduino Uno
- 2 LEDs (red and green)
- 2 push buttons
- 1 piezo speaker
- 4 resistors (2x 320Ω for the LEDs and 2x 10kΩ for the button circuits)
- Breadboard
- Jumper wires

## Circuit Diagram

The following image shows our complete circuit design created in Tinkercad.

<img width="588" height="291" alt="Screenshot 2026-12-01 at 8 02 55 PM" src="https://github.com/user-attachments/assets/4c0b683c-049d-43c2-a755-72a2db28444c" />


### Pin Connections

| Component | Arduino Pin | Purpose |
|---|---|---|
| Left LED (Red) | Digital Pin 9 | Displays the left light |
| Right LED (Green) | Digital Pin 8 | Displays the right light |
| Left Button | Digital Pin 3 | Registers left button presses |
| Right Button | Digital Pin 2 | Registers right button presses |
| Piezo Speaker (+) | Digital Pin 10 | Produces game sounds |
| Piezo Speaker (-) | GND | Ground connection |
| LEDs | GND | Ground connection |
| Buttons | 5V / GND | Button input circuit connections |

The LEDs use resistors to limit current, while the button circuits use resistors to provide stable input signals.

## How to Play

1. Start the game by powering on the Arduino.
2. The piezo speaker plays a short introductory tune.
3. The Arduino randomly selects and flashes one of the two LEDs.
4. Memorize the displayed sequence.
5. Repeat the sequence by pressing the corresponding left and right buttons in the correct order.
6. If the sequence is repeated correctly, a success sound plays and the game advances to the next level.
7. Each new level adds another random light to the existing sequence.
8. The player has 3 seconds to respond to each light. If the wrong button is pressed or the player does not respond in time, the game ends and a game-over tune plays.

The game automatically restarts after 2 seconds.

## Program Structure

The program is divided into several functions to keep the code organized and easier to understand.

| Function | Description |
|---|---|
| `playSound()` | Plays a sound at a specified frequency and duration. |
| `startTune()` | Plays the introductory tune when the game starts. |
| `correctSound()` | Plays when the player successfully completes a level. |
| `wrongSound()` | Plays when the player makes an incorrect move or times out. |
| `gameOverSound()` | Plays the ending tune when the game finishes. |
| `flashLight()` | Turns on the selected LED for 250 milliseconds. |
| `showSequence()` | Displays the complete sequence of lights using a for loop. |
| `readButton()` | Detects button presses and checks the 3-second response time. |
| `playGame()` | Controls the main game logic, sequence generation, and level progression. |

An integer array is used to store the sequence of lights. A value of `0` represents the left LED, while a value of `1` represents the right LED.

The program uses functions, arrays, loops, conditional statements, and constants to organize the game logic.

## How to Run the Game

1. Open the Arduino source file (`.ino`) in the Arduino IDE.
2. Connect the Arduino Uno to your computer using a USB cable.
3. Select **Arduino Uno** as the board under Tools.
4. Select the correct COM port under Tools > Port.
5. Upload the program to the Arduino.
6. Once the upload is complete, the game will automatically start.

The Serial Monitor can also be opened at a baud rate of 9600 to view additional game information, including the current level, LED sequence, and player inputs.

## Group Members

- Brett Smit
- Shawn Samadi
