## Build the sequence

Make **Code Buddy** remember every move and add a new one each turn.

Add `set [move] to ()`{:class="block3variables"} and `add [] to [buddy_moves]`{:class="block3variables"} under `say [Watch me] for (1) seconds`{:class="block3looks"}. Drag the `item () of [all_moves]`{:class="block3variables"} block from `perform_move ()`{:class="block3myblocks"} into `add [] to [buddy_moves]`{:class="block3variables"}. Move its `pick random () to ()`{:class="block3operators"} into `set [move] to ()`{:class="block3variables"}, then drag the `move`{:class="block3variables"} variable into the empty `item`{:class="block3variables"} input.

Add another `set [move] to ()`{:class="block3variables"}, `repeat ()`{:class="block3control"} around `perform_move ()`{:class="block3myblocks"}, and `change [move] by ()`{:class="block3variables"} inside the `repeat`{:class="block3control"}. Put `length of [buddy_moves]`{:class="block3variables"} in the `repeat`{:class="block3control"} and `item () of [buddy_moves]`{:class="block3variables"} in `perform_move ()`{:class="block3myblocks"}, then drag the `move`{:class="block3variables"} variable into the `item`{:class="block3variables"} block.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+set [move v] to (pick random (1) to (length of [all_moves v]))
+add (item (move) of [all_moves v]) to [buddy_moves v]
+set [move v] to (1)
+repeat (length of [buddy_moves v])
perform_move (item (move) of [buddy_moves v]) :: custom
change [move v] by (1)
end
```

## Now run your code

Click the green flag, wait for **Code Buddy** to finish, then click it again. Each time, **Code Buddy** repeats the earlier moves and adds one more.

![Code Buddy dances, then dances and blinks, then dances, blinks and waves.](images/step_5.gif){:width="450px"}
