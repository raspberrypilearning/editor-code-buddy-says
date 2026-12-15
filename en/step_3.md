## Add the other moves

Teach **Code Buddy** to dance, jump and blink.

## Step 1

Right-click the `if <> then`{:class="block3control"} block, choose **Duplicate** and attach the copy under it. In the copy, change `wave`{:class="block3operators"} to `dance`{:class="block3operators"} and choose `dance`{:class="block3looks"} in the first `switch costume to ()`{:class="block3looks"}.

Duplicate the last `if`{:class="block3control"} block twice more and change the copies in the same way for `jump`{:class="block3operators"} and `blink`{:class="block3operators"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
define perform_move (move :: custom-arg)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [dance]> then
switch costume to (dance v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [jump]> then
switch costume to (jump v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
+if <(move :: custom-arg) = [blink]> then
switch costume to (blink v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

## Step 2

Change `wave`{:class="block3myblocks"} to `jump`{:class="block3myblocks"} in `perform_move ()`{:class="block3myblocks"}.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
perform_move [jump] :: custom
```

## Now run your code

Click the green flag. **Code Buddy** says "Watch me", then jumps. Change `jump`{:class="block3myblocks"} to `dance`{:class="block3myblocks"} or `blink`{:class="block3myblocks"} to test the other moves.

![Code Buddy says "Watch me", jumps, then goes back to normal.](images/step_3.gif){:width="450px"}
