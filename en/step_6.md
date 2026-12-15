## Hand over to the player

## Step 1

After the `repeat`{:class="block3control"} loop, `broadcast`{:class="block3events"} a new message called `player turn`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
add (item (move) of [all_moves v]) to [buddy_moves v]
set [position v] to (1)
repeat (length of [buddy_moves v])
perform_move (item (position) of [buddy_moves v]) :: custom
change [position v] by (1)
end
+broadcast (player turn v)
```

## Step 2

Make a list called `player_moves`{:class="block3variables"}. Choose **For all sprites**.

When the player’s turn starts, clear `player_moves`{:class="block3variables"} and make **Code Buddy** say “You try”.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
start sound (you try v)
say [You try] for (1) seconds
```

## Now run your code

Click the green flag. **Code Buddy** performs the moves, then plays the `you try`{:class="block3sound"} sound and says "You try".

![Code Buddy dances and blinks, then says "You try".](images/step_6.gif){:width="450px"}
