After inserting the ModuleScript that manages the Playing and Cancelling ingame, here is how to play your created animations ingame!:

1. Firstly, require the ModuleScript
```lua
local TemmiesInstanceAnimator = require(game.ReplicatedStorage:WaitForChild("T.I.A"))
```

2. Once you do that, you can choose any animation you would like!
for me, I am going to choose my "test" animation I created.
<img width="240" height="89" alt="image" src="https://github.com/user-attachments/assets/2fc85d2b-99e6-4557-bf30-0badbfe8caa1" />

3. And now, you can load that animation like this:
```lua
local Animation = TemmiesInstanceAnimator:Load(script.Parent.TemmieTweens.test)
```

4. With this "Animation" value, you can now call 3 different functions:
```lua
Animation:Play()
Animation:Pause()
Animation:Unpause()
Animation:Cancel()
```

## It's as simple as that! have fun animating!


https://github.com/user-attachments/assets/f372e96b-65c3-43dc-b7ea-31922e217474

