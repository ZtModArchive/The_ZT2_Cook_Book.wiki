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

## Hello World

### Step 1: The task file

Let's create a file `HelloWorld.tsk` and put it in a `ai\tasks` folder.

Now, copy the following code and paste it into the file:

```xml
<BFAITaskTemplateList>
   <BFAITaskTemplate Name="HelloWorld" Priority="10" UniqueID="HelloWorld:Greeting">
      <BFAICreateData>
         <Subjects>
            <Rock_Savannah_Medium_A />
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

The task that is defined in the file we just made and filled will be executed when a Medium Savannah Rock exists in your zoo. This is important to know when we test our code in later steps.

### Step 2: The Lua code

Create a file `Program.lua` (case-sensitive) an put it inside the `scripts/hello` folder.

Inside the lua file we create a function `Greeting`:

```lua
function Greeting ()
    
end
```

In Lua we can output a text with the `print()` function. Call the `print()` function with the string `"Hello World!"` as the first argument.

Build your mod into a `.z2f` or `.zip` and start up Zoo Tycoon 2 and place down a Medium Savannah Rock, what happens?

If you didn't catch the output of Zoo Tycoon 2 with another program, you will not see your print output. If you did, you will get `"Hello World!"` as output after you have closed the game.

Zoo Tycoon 2 doesn't have a good way to output logs for example, this is important to know.

```
Extra knowledge: It is possible to see your printed output, but you will have to catch that output with an external program. But that is for another module
```

So, how do we output information we want to see?

There are many places where we can display strings in he game, for example: guest names, zoo name and animal names. However, the most convenient way to log data without the use of external programs is by displaying your data in the zoo messages panel.

Add the following line of code to your function:

```lua
displayZooMessageTextWithZoom("Hello from zoo messages!", 1, 30)
```

This function requires `scenario/scripts/misc.lua`.

Add the following at the top of your script:
```lua
include "scenario/scripts/misc.lua"
```

rebuild and test your mod, what is the result now?

If all went well, you should get a zoo message once your place a Medium Savannah Rock.

This was "Hello World" in Zoo Tycoon 2 Lua modding.