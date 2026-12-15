## Pick a random move

## Step 1

In `Variables`{:class="block3variables"}, choose **Make a List**. Name it `all_moves`{:class="block3variables"} and choose **For all sprites**.

Untick the box next to each list or variable you create to hide it on the Stage.

Clear `all_moves`{:class="block3variables"} at the start of the game, then add the four move names.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [start v]
switch costume to (normal v)
+delete all of [all_moves v]
+add [wave] to [all_moves v]
+add [jump] to [all_moves v]
+add [blink] to [all_moves v]
+add [dance] to [all_moves v]
broadcast (buddy turn v)
```

## Step 2

In `Variables`{:class="block3variables"}, choose **Make a Variable**. Name it `move`{:class="block3variables"} and choose **For all sprites**.

Use the orange `move`{:class="block3variables"} variable to store a random position in `all_moves`{:class="block3variables"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+set [move v] to (pick random (1) to (length of [all_moves v]))
perform_move [jump] :: custom
```

## Step 3

Use `item () of [all_moves]`{:class="block3variables"} to give `perform_move`{:class="block3myblocks"} the move at that position.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
set [move v] to (pick random (1) to (length of [all_moves v]))
+perform_move (item (move) of [all_moves v]) :: custom
```

## Now run your code

Click the green flag a few times. **Code Buddy** performs a random move each time.

![Code Buddy dances, blinks, then waves after saying "Watch me" each time.](images/step_4.gif){:width="450px"}

> [!TIP]
>
> **Why are there two blocks called move?**
>
> The orange `move`{:class="block3variables"} variable works in any script on any sprite. It holds a position in the list, such as `2`{:class="block3variables"}.
>
> The pink `move`{:class="block3myblocks"} input only works inside `perform_move`{:class="block3myblocks"}. It holds the name of the move at that position, such as `jump`{:class="block3myblocks"}.
