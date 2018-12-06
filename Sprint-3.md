## FLow chart:

 
![12](https://user-images.githubusercontent.com/42496004/49600299-e533cf80-f9a8-11e8-9061-4c79a71b87b4.PNG)


## Programming:

#include <Stepper.h>

const int stepsPerRevolution = 200;  

// change this to fit the number of steps per revolution

// for your motor

// initialize the stepper library on pins 8 through 11:

Stepper myStepper1(stepsPerRevolution, 8,9,10,11);  

Stepper myStepper2(stepsPerRevolution, 2,3,4,5); 

void setup() {

// set the speed at 60 rpm:

  myStepper1.setSpeed(60);

   myStepper2.setSpeed(60);

// initialize the serial port:

  Serial.begin(9600);

}

void loop() {

  // step one revolution  in one direction:

   Serial.println("clockwise");

  myStepper1.step(stepsPerRevolution);

   myStepper2.step(stepsPerRevolution);

  //delay(500);
  
   // step one revolution in the other direction:

  Serial.println("counterclockwise");

  myStepper2.step(-stepsPerRevolution);

myStepper1.step(-stepsPerRevolution);

  //delay(500); 

}

## Model:

 
![13](https://user-images.githubusercontent.com/42496004/49600708-d568bb00-f9a9-11e8-940d-423b7df782d9.PNG)
  

                                                fig.1 Lets Draw Bot

