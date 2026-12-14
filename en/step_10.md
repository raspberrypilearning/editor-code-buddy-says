## Check the moves

Check whether the player copied the moves correctly. If they did, start the next turn.

Add `wait until <>`{:class="block3control"} with `() = ()`{:class="block3operators"}, comparing `length of [buddy_moves]`{:class="block3variables"} and `length of [player_moves]`{:class="block3variables"}. Then add `set [accepting moves] to ()`{:class="block3variables"} and type `0`{:class="block3variables"}.

Add `if <> then else`{:class="block3control"} with `() = ()`{:class="block3operators"}, comparing the `buddy_moves`{:class="block3variables"} and `player_moves`{:class="block3variables"} list blocks. Inside the `if`{:class="block3control"}, add `start sound ()`{:class="block3sound"}, `say () for () seconds`{:class="block3looks"} and `broadcast ()`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to (1)
start sound (you try v)
say [You try] for (1) seconds
+wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
+set [accepting moves v] to (0)
+if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
end
```

## Now run your code

Click the green flag. When **Code Buddy** says "You try", copy the moves. **Code Buddy** says "Well done", then adds another move and performs the sequence again. If you make a mistake, nothing happens yet.

![Code Buddy says "Well done" after the player copies the wave, then performs wave and dance.](images/step_10.gif){:width="450px"}
