## Introduction

Zoo Tycoon 2 hides Lua exceptions when thrown. This is great for not breaking the flow of the game, but for developers it's quite a limitation. We want to see what went wrong in our code.

Luckily, we can catch exceptions when they are thrown, using Lua's `pcall()` function. If you are familiar with programming you might find that this conceptually looks a lot like try-catching.

## Step 1: writing our exception handler

Open a Lua script and add a function `tryCatch()`, which accepts one parameter `func`:

```lua
function tryCatch (func)

end
```

Now, we add two local variables `status` and `exception` and assign values to them using `pcall()` and our `func` parameter.

```lua
local status, exception = pcall(func)
```

if our code fails, status will be false, we can make use of that.

```lua
if not status then
    -- We are going to put our exception handling here
end
```

From the previous module, we displayed data in our zoo messages panel, let's display our `exception` in a zoo message.

## Step 2: let's make our code fail on purpose

In your entrypoint function call the `tryCatch()` function and pass in the logic from the previous module contained into an anonymous function as argument.

Looks something like this:

```lua
tryCatch(
    function()
        ...
    end
)
```

Now, create faulty code on purpose, we must find out if your exception handler works. You could for example use arithmetical functions on strings, or just call the `error()` function, which will manually throw an exception.

```lua
local arithmeticString = "this is a text" - "this is another text" -- throws exception
local exception = error("Such devastation, this was in fact my intention.") -- throws exception
-- any code after an exception is thrown will not be executed
displayZooMessageTextWithZoom("Will this work? No, it won't.", 1, 30)
```

## Step 3: It won't solve all your problems.

`pcall()` is a very nice thing to have, but it doesn't always handle exceptions the way you would like it to happen. For example, what if your includes are wrong? includes are put above your code, so they aren't inside of our pseudo-try-catch block. there is no way the game will then catch that exception.

Try it. mistype an include path and see what happens.