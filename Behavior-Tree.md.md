The basic mapping algorithm is completed by following the pool wall with a wall on the left and turning when nearing a front wall until the boat has returned to the original location. 

The behavior tree below is the way ros2 executes this path with the following steps.

1. Set the boats start position.
2. Wait for the user to press start on the web app.
3. Move forward until a set distance from the front wall keeping parallel with the left side wall. Once nearing the front wall turn 90 degrees right. 
4. Check to see if the boat has returned to the origin or if the user has pressed stop on Foxglove.
5. Once the boat has returned to the origin or the user has pressed stop slow the boat to a stopped position by reversing the engine until stopped.

[behaviorTree.pdf](https://github.com/user-attachments/files/16117536/behaviorTree.pdf)
