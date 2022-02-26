# - This page is under construction - 

## Step 1:
Find the component that is being executed.

## Step 2:
Find these lines:
```java
robot.setOnButtonPressed(8, EventHandler.combineAndCreate(event -> {
   // Stuff to be executed when the button is pressed
}, () -> {
   // Stuff to be executed when the button is **not** pressed
}
```
## Step 3:
Change the number (8) to what you want is to be. You can find a list of the button IDs [here](https://github.com/Esquimalt-Atom-Smashers/TowerofPower/wiki/Gamepad-Mapping#this-is-a-list-of-the-button-ids)