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

Now, throw an error inside our anonymous function.