# -- This page is under construction -- 

## Step 1:
Find the component that is being executed.

## Step 2:
Find these lines:
```java
robot.setOnButtonPressed(8, EventHandler.combineAndCreate(event -> {
   // Stuff to be executed
}, () -> {
   // Stuff to be executed when the button is not pressed
}
```
## Step 3:
Change the number (8) to what you want is to be.
<details> <summary> This is a list of button IDs. </summary> 
<ul>
<li> 0 - A
<li> 1 - B
<li> 2 - X
<li> 3 - Y
<li> 4 - Left bumper
<li> 5 - Right bumper
<li> 6 - Back button
<li> 7 - Start button
<li> 8 - Push down left joystick
<li> 9 - Push down right joystick
<ul>
</details>
// cheese