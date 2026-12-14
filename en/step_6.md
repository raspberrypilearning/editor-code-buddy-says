## Hand over to the player

Tell the player when it's their turn to copy the moves.

## Step 1

Add `broadcast ()`{:class="block3events"} to the end of the `when I receive [buddy turn]`{:class="block3events"} script, after the `repeat`{:class="block3control"}. Make a new message called `player turn`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
add (item (move) of [all_moves v]) to [buddy_moves v]
set [move v] to (1)
repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v]) :: custom
change [move v] by (1)
end
+broadcast (player turn v)
```

## Step 2

Add `when I receive ()`{:class="block3events"} for `player turn`{:class="block3events"}, then `delete all of [player_moves]`{:class="block3variables"}, `start sound ()`{:class="block3sound"} and `say () for () seconds`{:class="block3looks"}.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
start sound (you try v)
say [You try] for (1) seconds
```

## Now run your code

Click the green flag. **Code Buddy** performs the moves, then plays the `you try`{:class="block3sound"} sound and says "You try".

![Code Buddy dances and blinks, then says "You try".](images/step_6.gif){:width="450px"}
