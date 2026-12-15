## Build the sequence

## Step 1

Make a list called `buddy_moves`{:class="block3variables"}. Choose **For all sprites**.

Save the chosen move in `buddy_moves`{:class="block3variables"}. You can right-click `item () of [all_moves]`{:class="block3variables"} and choose **Duplicate**.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
+add (item (move) of [all_moves v]) to [buddy_moves v]
perform_move (item (move) of [all_moves v]) :: custom
```

## Step 2

Set `move`{:class="block3variables"} to `1`{:class="block3variables"} and play the first move in `buddy_moves`{:class="block3variables"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
add (item (move) of [all_moves v]) to [buddy_moves v]
+set [move v] to (1)
+perform_move (item (move) of [buddy_moves v]) :: custom
```

## Step 3

Use a `repeat`{:class="block3control"} loop to play the whole list. Increase `move`{:class="block3variables"} by `1`{:class="block3variables"} after each move.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
add (item (move) of [all_moves v]) to [buddy_moves v]
set [move v] to (1)
+repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v]) :: custom
+change [move v] by (1)
end
```

## Now run your code

Click the green flag, wait for **Code Buddy** to finish, then click it again. Each time, **Code Buddy** repeats the earlier moves and adds one more.

![Code Buddy dances, then dances and blinks, then dances, blinks and waves.](images/step_5.gif){:width="450px"}
