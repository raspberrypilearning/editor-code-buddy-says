## Game over

In the `else`{:class="block3control"} section, make **Code Buddy** tell the player to try again and `broadcast`{:class="block3events"} `start`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [moves allowed v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [moves allowed v] to (0)
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
+start sound (uh oh v)
+say [You went wrong. Try again] for (2) seconds
+broadcast (start v)
end
```

## Now run your code

Click the green flag. After “You try”, copy the sequence but get the last move wrong. **Code Buddy** should start a new game with just one move.

![The player clicks blink instead of wave. Code Buddy says "You went wrong. Try again", then starts again with one move.](images/step_11.gif){:width="450px"}
