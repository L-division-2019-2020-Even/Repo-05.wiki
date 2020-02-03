# 1. Problem Definition

### Need statement:
 Jayanthi electronics is into the business of producing indoor decoratives.Customer survey report of the company shows that people get more attracted towards decoratives that have intricate moving mechanisms and displays different patterns of light and colour.

## 1.1 Question and answer
| Question|Answer|objective/function/objective|
|---|---|---
1)What is the dimension of the product?|Product is of 20 cubic centimeters|Constraint
2)Is the product automatic or manual?|The product is semi-automatic|Objective
3)Is the product portable or not?|It's portable|Constraint
4)What is the battery life of the product?|3 hours|Constraint
5)Is anything else included other lightning part?|It is included with music system and temperature detector along with lightning part.|Function
6)What is cost of the product ?|It ranges from 1500 to 2000|Constraint
7)Is there any bluetooth connection available for this product?If yes,what is its range?|It's range is approximately 10 feet.|Constraint
8)Does the product have sensing part?|Yes|Function
9)What is basis on which the light flickers?|It changes according to intensity of sound and with changing temperature.|Function
10)Is there any provision to know about the temperature?|We can know about the temperature as there is a display screen|Function

## 1.2 Basic survey and requirements
|Observation from survey|Requirements|
|---|---
1.Weight of the product|It should be light weight and easy to carry.
2.compatibility|It should easily fit in small and tight places.
3.Cost|It ranges between Rs 1500 to  Rs 2000.
4.Materials to be used|Material should be light weight and non toxic. 
5.Safety|The product should be non-flammable and there should not be any leakage of current.

## 1.3 Identifying Client's Objectives
_Step 1_: Prepare a list of design objectives

 |Sl.No|Objective
 |---|---
 1.| The product must be portable.
 2.| The product should be safe to work with i.e there should not be any leakage of current from it.
 3.|It should be attractive.
 4.|The clarity of sound must be good(music player).
 5.|The product must be efficient.
### Problem Definition 1.1 :
Design a decorative product which is portable,user friendly, must be attractive and works efficiently.

## 1.4 Identify constraints
_Step 1_: Prepare a list of design constraints

|Sl.No|Constraints
|---|---
1.|Machine should be less weighted.
2.|Dimensions 20 cubic centimeter.
3.|Cost of the product must be within Rs 2000.
4.|The product must work for 3 long hours continuously.
### Problem Definition 1.2 :
Design a decorative product which is portable,user friendly, must be attractive and works efficiently.It should be light weighted, cost should not exceed 2000Rs. The product should not exceed the volume of 20 cubic cm and should work continuously for 3 hours.

## 1.5 Establish Functions
_Step 1_: Prepare a list of design functions
 
|Sl.No|Function
 |---|---
 1.|It detects the surrounding temperature and displays it.
 2.|If motion is for 3sec then music player starts.
 3.|Flicker the light according to the surrounding sound.
 4.|Indicate temperature of surrounding using different colors of LED.
### Problem Definition 1.3 :
Design a decorative product which is portable,user friendly, must be attractive and works efficiently.It should be light weighted, cost should not exceed 2000 Rs. The product should not exceed the volume of 20 cubic cm and should work continuously for 3 hours.The product must sense surrounding temperature, display it and indicate using LED. It should start the music player when there is motion for 3sec. It should also flicker the light according to the surrounding sound. 

# 2. Conceptual Design and Product Architecture
## 2.1 Establishing Functions

|Sl.No|Functions
|---|---|
|1.|Sense Motion
|2.|Sense Temperature
|3.|Sense Sound
|4.|Display Temperature
|5.|Take input to play music
|6.|Play music


## 2.2 Function tree
![Function Chart](https://user-images.githubusercontent.com/60101941/73291688-b0c34880-4226-11ea-8a24-dfc32f4155f9.png)


## 2.4 Establishing Means – Morphological Chart
![Morpho image](https://user-images.githubusercontent.com/60101941/73139521-d15b9900-4094-11ea-9f99-8552b3b323f5.png)


***
# 2.6 Concept Selection

# 2.6.1 Weightage to objective

|sl.no|Objectives|Weightages
|---|---|---
1.|Portability|8
2.|cost|7
3.|Aesthetics |9
4.|user-friendly|5
5.|Music player|6

# 2.6.2 Pugh chart

|objectives|concept-1|concept-2|concept-3|concept-4
|---|---|---|---|---
|Portability|++|Datum|-|-
|cost|+|Datum|-|+
|Aesthetics|+|Datum|+|-
|User-friendly|++|Datum|-|+
|Music player|+|Datum|+|-
|+ score| +48 | 0 | +15 | +12 |
|- score| 0 | 0 | -20  | -23 |
|total| 48 |  0| -5 |-11  |

# 2.6.3 Justification

|Concepts|objectives|Score given|Justification
|---|---|---|---
|concept 1|Portability|++|It is not fixed to wall or any support(can be moved) and is light in weight.
|         |cost|+|Materials used are cheaper.
|         |Aesthetics|+|The design is very attractive.
|         |Efficiency|++|It works efficiently and is easy to operate.
|         |Music player|+|The sound quality is good and clear.
|concept 2|Portability|Datum|It is semi-portable and moderate in weight.
|         |cost|Datum|It is cost effective(components used are bit cheaper).
|         |Aesthetics|Datum|It has modest design
|         |Efficiency|Datum|Due to its complex design it's working is not that efficient.
|         |Music player|Datum|The sound played is louder.
|concept 3|Portability|-|It is non-portable(fixed to wall).
|         |cost|-|It is not cost efficient.
|         |Aesthetics|+|It is attractive due to its intricate design.
|         |Efficiency|-|It has slow response to music and motion(movement near it).
|         |Music player|+|The sound played is clear.
|concept 4|Portability|-|The size of the model is quite larger so it is difficult to move it from one place to another.
|         |cost|-|It is cost efficient due to the materials used.
|         |Aesthetics|+|The design used is simple and common.
|         |Efficiency|-|It's response to the input is good and is efficient.
|         |Music player|+|The sound quality is poor and low.


















                                                 
                 
                  







