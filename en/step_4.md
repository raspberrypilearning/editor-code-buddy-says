## Pick a random move

Make **Code Buddy** choose a different move each time.

## Step 1

Add `delete all of [all_moves]`{:class="block3variables"} and four `add [] to [all_moves]`{:class="block3variables"} blocks to the `when I receive [start]`{:class="block3events"} script. Type `wave`{:class="block3variables"}, `jump`{:class="block3variables"}, `blink`{:class="block3variables"} and `dance`{:class="block3variables"} in the `add`{:class="block3variables"} blocks.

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

Drag `item () of [all_moves]`{:class="block3variables"} into `perform_move ()`{:class="block3myblocks"}. Put `pick random () to ()`{:class="block3operators"} in its first input, then `length of [all_moves]`{:class="block3variables"} in the second input of `pick random`{:class="block3operators"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+perform_move (item (pick random (1) to (length of [all_moves v])) of [all_moves v]) :: custom
```

## Now run your code

Click the green flag a few times. **Code Buddy** performs a random move each time.

![Code Buddy dances, blinks, then waves after saying "Watch me" each time.](images/step_4.gif){:width="450px"}
