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
<details> <summary> You can find a list of the button IDs here. </summary> 
<ul>
<li> 0 - A </l>
<li> 1 - B </l>
<li> 2 - X </l>
<li> 3 - Y </l>
<ul>
</details>