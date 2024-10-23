# week 4 - 23/10/24


# week 3 - 16/10/24
Brainstorming on the robot architecture (from the mobile base to the stacking mechanism)
For the moment all hardware option are using things we already have at the club or that are mine (Alexis). 

## Microcontroller
**Options** : 
- arduino uno or mega
- esp32 
- teensy 3

**Choice** : for the main microcontroller we will use a teensy 3 as it has a lot of computing power, and we don't need the wireless capability of the esp, but for the SIMA the esp is still a solid option as it is very inexpensive

## Mobile base
The goal is to have a robot that can move everywhere while being able to locate it over the 100s of the match

**Options** :
- DC motors or step motors
- normal wheel or mecanum wheels

**choice** : for the moment we will try to make a simple base with just 2 DC motors (with encoders) and try if the localization is good enough 
maybe go to a more complex option if it works well quickly actually setp motor are a solid option


**Prototype** : we can start prototyping that next week, we need:
- teensy 
- 2 DC motors with encoders
- motor driver
- battery (or 12V power supply with extension cord)

## Stacking cans

For the moment to keep things simple we want to make 2 level tribune because we can do it out of a single depot.
The idea is to move the entire depot to a construction location and then to stack the tribune.
Here is the idea on how to stack them :
![2024-10-22_23h03_27](https://github.com/user-attachments/assets/5703b085-0eee-4731-b024-243c51a401e9)

For the actual solution there are multiple option

**Options** for the Hardware : 
- servos or step motor
- threaded rod or belts
- linear rail or linear bearing on round saft

we haven't decided yet on what to use exactly

For grabbing the cans we plan on using but with permanent magnet because electromagnet tend to still stick after deactivating them, and we don't have any.
That means using servos to engage or not the magnets.



# week 2 - 09/10/24
Study of the general rules and game rules, brainstorming on the strategies (which points do we want to try to get)

# week1 - 02/10/24
Brainstorming on the project management and team organization