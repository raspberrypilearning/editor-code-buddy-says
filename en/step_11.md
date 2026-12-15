## Game over

## Step 1

In the `else`{:class="block3control"} section, make **Code Buddy** tell the player to try again and `broadcast`{:class="block3events"} `start`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to (0)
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

## Step 2

Clear `player_moves`{:class="block3variables"} and `buddy_moves`{:class="block3variables"} when a new game starts.

```blocks3
when I receive [start v]
set [accepting moves v] to (0)
switch costume to (normal v)
+delete all of [player_moves v]
+delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```

## Now run your code

Click the green flag. After “You try”, copy the sequence but get the last move wrong. **Code Buddy** should start a new game with just one move.

![The player clicks blink instead of wave. Code Buddy says "You went wrong. Try again", then starts again with one move.](images/step_11.gif){:width="450px"}
