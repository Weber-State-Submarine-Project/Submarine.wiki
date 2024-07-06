The basic mapping algorithm is completed by following the pool wall with a wall on the left and turning when nearing a front wall until the submarine has returned to the original location. 

The behavior tree below is the way ros2 executes this path with the following steps.

1. Set the submarine start position.
2. Wait for the user to press start on the web app.
3. Move forward until a set distance from the front wall keeping 1-3 meters from the left side wall. Once nearing the front wall turn 90 degrees right. 
4. Check to see if the sub has returned to the origin or if the user has pressed stop on the web app.
5. Once the sub has returned to the origin or the user has pressed stop slow the submarine to a stopped position by reversing the engine until stopped.

[behaviorTree.pdf](https://github.com/user-attachments/files/16117536/behaviorTree.pdf)
