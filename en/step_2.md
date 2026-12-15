## Make Code Buddy wave

Make a block that **Code Buddy** can use to perform any move, starting with a wave.

## Step 1

Go to `My Blocks`{:class="block3myblocks"} and click **Make a Block**. Name the block `perform_move`{:class="block3myblocks"}, click **Add an input number or text** and name the input `move`{:class="block3myblocks"}. Click **OK**.

![The Make a Block window with a block called perform_move and an input called move.](images/make-a-block.png){:width="400px"}

## Step 2

Add `if <> then`{:class="block3control"} under `define perform_move (move)`{:class="block3myblocks"}. Put `() = ()`{:class="block3operators"} in the condition, drag `move`{:class="block3myblocks"} from the `define`{:class="block3myblocks"} block into its left side and type `wave`{:class="block3operators"} in its right side.

Inside the `if`{:class="block3control"}, add `switch costume to ()`{:class="block3looks"}, `wait () seconds`{:class="block3control"}, `switch costume to ()`{:class="block3looks"} and `wait () seconds`{:class="block3control"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
define perform_move (move :: custom-arg)
if <(move :: custom-arg) = [wave]> then
switch costume to (wave v)
wait (0.5) seconds
switch costume to (normal v)
wait (0.5) seconds
end
```

## Step 3

Add `perform_move ()`{:class="block3myblocks"} to the end of the `when I receive [buddy turn]`{:class="block3events"} script and type `wave`{:class="block3myblocks"} in it.

```blocks3
when I receive [buddy turn v]
wait (0.1) seconds
start sound (watch me v)
say [Watch me] for (1) seconds
+perform_move [wave] :: custom
```

## Now run your code

Click the green flag. **Code Buddy** says "Watch me", then waves.

![Code Buddy says "Watch me", waves, then goes back to normal.](images/step_2.gif){:width="450px"}
