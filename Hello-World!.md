NOTE: This guide does expect you to have basic knowledge of tasks in Zoo Tycoon 2 and XML.

## Introduction

Zoo Tycoon 2 Lua works with tasks, which are defined in `.tsk` and `.beh` files. You can assign a Lua script to a task.

Let's take a look at this:

```xml
<BFAITaskTemplateList>
<BFAITaskTemplate>
...
    <BFBehExecTask>
        <BFBehScript context="behavior" file="scripts/Example.lua" function="ExampleFunction" />
    </BFBehExecTask>
...
</BFAITaskTemplate>
</BFAITaskTemplateList>
```
The script is referenced in a `BFBehScript` element, which is contained by the `BFBehExecTask` element.

The most important attributes of this `BFBehScript` are:
*   `file` - a path to your Lua script file, relative from the ZT2 root.
*   `function` - this is the function that will be executed first when the task fires. we'll call this the "entrypoint" from now on.

The entrypoint is just a regular function in Lua.

```lua
-- two ways of assigning a name to a function.

-- Named function
function Example ()
    ...
end

-- Anonymous function assigned to variable
Example = function ()
    ...
end
```

Lua syntax is a bit unconventional, since it doesn't use curly braces, but rather use keywords like `end`, `do` and `then`.

## Hello World

<details>
<summary>Step 1: The task file</summary>

Let's create a file `HelloWorld.tsk` and put it in a `ai/tasks` folder.

Now, copy the following code and paste it into the file:

```xml
<BFAITaskTemplateList>
<BFAITaskTemplate Name="HelloWorld" Priority="10" UniqueID="HelloWorld:Greeting">
    <BFAICreateData>
        <Subjects>
            <animal />
        </Subjects>
        <Targets>
            <self />
        </Targets>
        <Objects></Objects>
    </BFAICreateData>
    <BFAIEvalData fixedScore="10000" />
    <BFBehExecTask>
        <BFBehScript context="behavior" file="" function="" />
    </BFBehExecTask>
    <BFAICompletionData />
    <BFAIFailureData>
        <BFBehExecTask>
            <BFBehPlaySet behSet="FailureSet" />
        </BFBehExecTask>
    </BFAIFailureData>
</BFAITaskTemplate>
</BFAITaskTemplateList>
```

We want to reference a lua file and a function for this task, can you fill in the attributes to reference the file `scripts/hello/Program.lua` and the entrypoint function `Greeting`?

```
HINT: These attributes are from the `BFBehScript` element, as described in the Introduction.
```

The task that is defined in the file we just made and filled will be executed when you place an animal in your zoo. This is important to know when we test our code in later steps.
</details>

<details>
<summary>Step 2: The Lua code</summary>

Create a file `Program.lua` (case-sensitive) an put it inside the `scripts/hello` folder.

Inside the lua file we create a function `Greeting`:

```lua
function Greeting ()
    
end
```

In Lua we can output a text with the `print()` function. Call the `print()` function with the string `"Hello World!"` as the first argument.

Build your mod into a `.z2f` or `.zip` and start up Zoo Tycoon 2 and adopt an animal, what happens?

If nothing happened, that is intentional. This goes to show that Zoo Tycoon 2's logginf features are very limited. If you have programming experience, you might find this very unintuitive, but remember, your Zoo Tycoon 2 installation is probably a release build and not a development one, so logging being disabled isn't unconventional.

> <details>
> <summary>Extra info</summary>
> It is possible to see your printed output,
> but you will have to catch that output with an external program.
> </details>

So, how do we output information we want to see?

There are many places where we can display strings in he game, for example: guest names, zoo name and animal names. However, the most convenient way to log data without the use of external programs is by displaying your data in the zoo messages panel.

Add the following line of code to your function:

```lua
displayZooMessageTextWithZoom("Hello from zoo messages!", 1, 30)
```

This function requires `scenario/scripts/misc.lua`.

The second argument is the colour of the message and the third is how many seconds the message should stay displayed.

Zoo message colour options:
| -1  | 0     | 1     |
|-----|-------|-------|
| Red | White | Green |

Add the following at the top of your script:
```lua
include "scenario/scripts/misc.lua"
```

rebuild and test your mod, what is the result now?

If all went well, you should get a zoo message once your place an animal.

> Possible answer

```lua
include "scenario/scripts/misc.lua"

function Greeting ()
    displayZooMessageTextWithZoom("Hello from zoo messages!", 1, 30)
end
```

</details>

<details>
<summary>Step 3: Hello, is it me  you're looking for?</summary>

Now what if we want to get info about the animal we just placed? We can access the animal's data from the Lua code.

Look at this snippet from the `.tsk` file:

```xml
<BFAICreateData>
    <Subjects>
        <animal />
    </Subjects>
    <Targets>
        <self />
    </Targets>
    <Objects></Objects>
</BFAICreateData>
```

We can see `Subjects`, `Targets` and `Objects`. These are passed to our entrypoint as an argument. `Subjects` is the first index of this argument, `Targets` is the second and `Objects` is the third.

We will take a look at the first argument: `Subjects`. Our subject is the animal.

Let's change our function `Greeting` to have one parameter named `args`.

```lua
function Greeting (args)
    
end
```

Now we select the first index from `args`. Lua indexing starts at 1, in many other languages indexing starts at 0, so this might be some getting used to for some people.

```lua
args[1] -- selecting the first index of args
```

But, we are not ready yet. We need to get the value from the index.

```lua
args[1].value
```

And we need to resolve it.

```lua
resolveTable(args[1].value)
```

To get the name, we need to use this:
```lua
local animal = resolveTable(args[1].value)
local name = animal:BFG_GET_ATTR_STRING("s_name")
```

Now, let's try displaying a zoo message containing the text "Hello \<animal name\>".

> Possible answer

```lua
include "scenario/scripts/misc.lua"

function Greeting (args)
    local animal = resolveTable(args[1].value)
    local name = animal:BFG_GET_ATTR_STRING("s_name")
    displayZooMessageTextWithZoom("Hello "..name, 1, 30)
end
```

</details>

<details>
<summary>Step 4: Point-and-click adventure</summary>

`displayZooMessageTextWithZoom()` accepts an optional fourth argument, which is an entity. Entities include guests, staff, and you guessed it, animals. The subject of the task is an animal, which means we can use the animal as a position marker for the zoo message.

`displayZooMessageTextWithZoom()` Parameters:
| Parameter 1 | Parameter 2 | Parameter 3  | Parameter 4 |
|-------------|-------------|--------------|-------------|
| Message     | Colour      | Display time | Location    |

> Possible answer

```lua
include "scenario/scripts/misc.lua"

function Greeting (args)
    local animal = resolveTable(args[1].value)
    local name = animal:BFG_GET_ATTR_STRING("s_name")
    displayZooMessageTextWithZoom("Hello "..name, 1, 30, animal)
end
```
</details>

## Summary

*   Zoo Tycoon 2 Lua scripts are linked to a task.
*   Tasks may be defined in `.tsk` or `.beh` files.
*   Lua scripts are assigned to a task in the `BFBehScript` element, with `file` being a path to your script file and `function` being your entrypoint.
*   A Lua script entrypoint may accept values from the task as an argument
*   The first argument given to the entrypoint is the Subject.
*   The Second argument given to the entrypoint is the Target.
*   The Third argument given to the entrypoint is an object.
*   You can display data via `displayZooMessageTextWithZoom()`.
*   You can set a message, colour, display time and location for `displayZooMessageTextWithZoom()`.