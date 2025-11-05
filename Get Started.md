> [!TIP] About this page
> This page will tell you how to get started with Floating UI and quickly create your first UI.

## 1. Initialize the Floating UI

To initialize Floating UI(FUI), you need to run command:

```mcfunction
/function floating_ui:init
```

> [!TIP]
> In this wiki, if the command is starting with `/`, you should run it in chat.

You can run this command either in the chat or in command block, even add this function to `#minecraft:load`. But Floating UI will not add this function to `#minecraft:load` automatically.

After running this command, you should see a green success message and without any error in your chat.

## 2. Load and Create your UI

Running the command below to load a simple UI layout data:

```mcfunction
data modify floating_ui:input data set value {、
    "type":"panel",\
    "size":[5f,5f],\
    "child":[\
        {\
            "type":"button",\
            "y":0.3,\
            "size":[2.5f,2.5f],\
            "item":{"id":"apple"}\
        }\
    ]\
}
```

This command is recommended to use in a mcfunction file. Mcfunction file supports line warping, so you can write your layout data in multiple lines, which is easier to read and maintain.

After that, running the command below in chat to create your UI in front of you:

```mcfunction
/function floating_ui:.player_new_ui
```

> [!TIP] floating_ui:.player_new_ui
> This function is used to create a new UI owned by the executor (must be a player).

By this way, you can see a simple UI with an apple button on a glass panel floating in front of you. If you are in a multiplayer world, this UI can be seen by all players but can only be interacted by you.

But for now, clicking the button does nothing because we haven't binding any events to it. In the next few pages, we will learn how to bind events to UI elements.

After creating a ui, a unique numeric identifier of its root entity will be stored in the score holder `return` on scoreboard `floating_ui.temp`. You may preserve this identifier for subsequent operations.

## 3. Dispose a UI

The easiest way to dispose a UI is to execute function `floating_ui:.player_dispose_ui` in the chat. This function will dispose all UI owned by the executor.

Or if you want to dispose a specific UI, you can use function `floating_ui:_dispose_ui`:

```mcfunction
execute as @e[tag=floating_ui_root] \
    if score @s floating_ui.uid matches <the ui's uid> \
    run function floating_ui:_dispose_ui
```

This function will need the unique identifier of the UI to dispose, so always make sure to store the identifier of the UI.

## 4. World UI

Using `floating_ui:.player_new_ui` will create a UI only for the player who executed the command, but what if you want to create a UI for all players to interact with?

In this case, you can use `floating_ui:.world_new_ui` instead to create a world UI:

```mcfunction
/function floating_ui:.world_new_ui
```

This function will also create a unique identifier for the UI, stored in the score holder `return` on scoreboard `floating_ui.temp`.

When you dispose a world UI, you can still use `floating_ui:_dispose_ui` to dispose it. Or you can also use `floating_ui:world_dispose_ui_looked_by_player` to dispose all world UI looked by the executor player.
