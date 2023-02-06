# Configuration

Here you can find everything about the GuiBuilder configuration. This may feel a little overwhelming but not to worry! You can skip to the part you need, or if you are confused by how the plugin works in general you can read everything. In this page we first look at how the general structure works. After that we look at how to create a GUI and lastly we look at the different functions and how to implement them. We have a couple of examples you can copy and modify if needed!

## Structure

The configuration file has a specific structure which you can use to create your own GUI's.

In the following example, you can see the structure of a complete GUI.

```
 example:
  name: "Example GUI 2!"
  row1:
    1:
      item: "Diamond"
      name: "Example"
      function:
        type: "internal"
        internal_function: "open example"
```

###### GUI values
Let's go over this! The GUI begins with its name, keep in mind this is also the name used to open the GUI. Every indent is two spaces, meaning the following value (`name:`) is two spaces from the left. In the name value you can set the name of the GUI when it is opened. 

You also need to add your GUI name to `GUIlist`! In our previously mentioned example we have to add 'example' to the GUIlist.

###### Creating an item
After we have set the name we can start adding things in our GUI. The plugin will automatically detect the size of the GUI, so there is no need to worry about that. You can set the row in which you want to add an item first, this is still one indent from left. Examples: `row1:`, `row2:` or `row6:`. After having specified the row we can add an indent and what slot we want to use. In the example this is `1:`. Then we can start modifying our item.

###### Modifying an item
After we have created an item, it's time to modify it. We can do this by adding the item type, name, lore(s) and a function.

Let's start with the item type. First of all we need to add an indent again, after that we can set the `item:` to any item or block _type_. Keep in mind this may be different from the item _name_. 

If you do not know what type an item is, you can visit [this](https://minecraftitemids.com/) to find the item ID. If you remove `minecraft:` from the front, you are left with the item type.

After having set the item type, we can set the name. We can do this by adding the `name:`.

We can also set one or multiple lores, like this:
```
      item: "Gray_stained_glass_pane"
      name: "&aBungeecord example"
      lore1: "&lLine 1 example"
      lore2: "&c&lLine 2 example"
      function:
        type: "connect"
        connect: "smp"
```
If you just need one lore, you can add `lore1`. If you need multiple lores, you can also add `lore2`, `lore3` and so on.

Great! We have added all the item information. Now it's just the function left! You can find more information about the different functions and what to add in your configuration.

## Functions

If we want to add a function to our item, we first have to start by adding a `function:` field in our configuration after the item information like `name` or `item`. After that we can add another indent and start adding information about our function.

It's important to note that when a function is applied to an item in the GUI, the player can't remove the item except for the clickable function. Every item must hold one function.

###### Placeholder

The easiest function is the placeholder function, this just makes sure the player can't take out the item, or use it in any way.
To do this we first need to add a function `type:`. In this case that is just placeholder:
```
      item: "green_bed"
      name: "example"
      lore1: "&lLore example"
      function:
        type: "placeholder"
```
And for the placeholder function, that is everything we need to do! You now have a working placeholder item in your GUI.

###### Connect

The connect function is able to send the player to a different bungeecord server. For this, we have to first add a function type again. In this case it should be `connect`. After that we also have to add a `connect` value, with the name of the server (as in your bungee.yml file). An example of a full connect item that sends the player to the server 'smp':
```
      item: "green_bed"
      name: "example"
      lore1: "&lLore example"
      function:
        type: "connect"
        connect: "smp"
```
For the connect function, that is all we need to do!

###### Command

The command function makes the console or player execute a command. To get this set up we first have to add a function type again. In this case it should be `command`. After that we need to add a `command_executor` value which can either be `player` or `console`. Lastly we need to add a `command` value which you can set to the command that needs to be ran. You do not need to add a '/' before the command itself.
A full working example would look like this:
```
      item: "green_bed"
      name: "example"
      lore1: "&lLore example"
      function:
        type: "command"
        command_executor: "console"
        command: "say This is an example command!"
```
For the command function, that is all we need to do!

###### Internal

The internal command allows an item to be clickable, open another GUI or close the GUI. Because it has multiple different options this needs the most configuration but it is still easy to follow!
First of all we need to start with adding a function type again. This should be `internal`. After that we need to add a `internal_function` value. You can set this to one of these:
* `close` which closes the GUI.
* `open <gui name>` this opens a new GUI with the name you put in. 
* `clickable` this makes the item clickable and the item can now be taken out of the GUI.

A couple of examples:
```
      item: "green_bed"
      name: "example"
      lore1: "&lLore example"
      function:
        type: "internal"
        internal_function: "open example"
```
```
      item: "green_bed"
      name: "example"
      lore1: "&lLore example"
      function:
        type: "internal"
        internal_function: "clickable"
```
And that is everything you need for the internal function!

## Support
Getting the hang of how to configure a GUI can take some time! Are you running into an issue or do you need more help? Visit [our Discord](https://discord.gg/uyCAyNhd75).