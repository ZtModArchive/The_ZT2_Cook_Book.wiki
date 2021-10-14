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

### Step 2: The Lua code