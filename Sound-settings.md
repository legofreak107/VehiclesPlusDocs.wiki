Every vehicle can have sound effects, the way you do this is explained here.  
  
To set the sound settings for a specific vehicle you will need to add this to the sounds.yml file.  
For this tutorial, I will be using examplebike as the name of the vehicle.  
  

This is the engine idle sound, it is played when the vehicle is standing still.
The sound value is the sound to be played, and the duration value is the duration of the track,
```yml
 examplebike-engine-idle:
    sound: car.idle
    duration: 6
```  
  

This is the engine start sound, it is played when the vehicle is being started
The sound value is the sound to be played, and the duration value is the duration of the track,
```yml
  examplebike-engine-start:
    sound: car.start
    duration: 2
```  
  

This is the engine accelerate sound, it is played when the vehicle is accelerating
The sound value is the sound to be played, and the duration value is the duration of the track,
```yml
  examplebike-engine-accelerate:
    sound: car.accelerate
    duration: 2
```  
  

This is the engine driving sound, it is played when the vehicle is driving
The sound value is the sound to be played, and the duration value is the duration of the track,
```yml
  examplebike-engine-driving:
    sound: car.driving
    duration: 2
```  
  

This is the engine deaccelerating/braking sound, it is played when the vehicle is braking
The sound value is the sound to be played, and the duration value is the duration of the track,
```yml
  examplebike-engine-slowingdown:
    sound: car.slowingdown
    duration: 2
```  
  

