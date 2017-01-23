**HAVING A BASIC UNDERSTANDING OF LUA IS IMPORTANT! THIS GUIDE ASSUMES YOU DO**

Everything in Consequence revolves around the Event system built into MinecraftForge. Events fire at various times within the Minecraft game, and Modders can utilize their own code to act on those events and manipulate their outcome. It's a system that's fairly straight-forward, and is the easiest to use while still providing a great deal of power to the end user

To start, I'll walk you through creating a basic script that simply displays the Player's current position in the top-left corner of the screen.

Let's start by creating the initial files you'll need.

In your Minecraft configuration directory, you'll find a `consequence` folder. Inside there, you'll find two folders, one named `adapters`, and one named `scripts`. If you're missing any of these, either run Minecraft again, or just create them. We're going to focus on the `scripts` folder for now, but feel free to see the section on Adapters if you're curious.

Inside the `scripts` folder, create a new folder called `position`, and inside that, make an `info.json` file, and a `main.lua` file. The JSON file allows Consequence to know where to find your script, and also lets you specify a simple way to identify it while in-game.

Place this inside your `info.json` file. For more information, be sure to check the section of the wiki for this file

```
{
  "tag": "position",
  "main_file": "main.lua"
}
```

Simply, this tells Consequence that your entire script can be referred to as `position`, and that your code can be found in the `main.lua` file.

Next, I'll show you the complete code for our `main.lua` file, and then break it down piece by piece

```
function main(registry)
    registry.register_event_handler("event.tick.render", render_event)
end

function render_event(event)
    if client.get_world() == nil then
        return
    end

    local font_renderer = client.get_font_renderer()
    local player = client.get_player()

    font_renderer:draw_string("X: " .. player.x, 5,  5, 0xFFFFFF)
    font_renderer:draw_string("Y: " .. player.y, 5, 15, 0xFFFFFF)
    font_renderer:draw_string("Z: " .. player.z, 5, 25, 0xFFFFFF)
end
```

Looks pretty simple, right?

No?

Well, either way, I'll break it down for ya!

First off, every script **MUST** have a function called `main`, and taking one argument, which is the initial registry. The registry is where your script can define all the events it needs to listen out for, and what function will handle them. 

```
function main(registry)
    registry.register_event_handler("event.tick.render", render_event)
end
```
Here you can see we're going to listen out for `event.tick.render`, which is called every frame, a perfect place for us to render something! For more information about what events are available to you, check out the Events section of the wiki. Another thing to keep in mind is whatever function you define as being the event handler must also take one argument, which is the event itself. Some events carry extra information with them, some (like the render event) don't.

Next, it's down to handling the event itself

```
if client.get_world() == nil then
    return
end
```

First thing we're doing is seeing if the world actually exists. If there's no world, there's no player, and no position to be kept informed of. One thing you'll notice is I call `client.get_world()`, but `client` hasn't been defined anywhere. Various utilities and other important information that aren't dependent on a specific event are available to your scripts anywhere you need them. Check out the Libraries section of the wiki.

The client one is a special one because it only exists when the script is running on the client. This won't be true for every event, and it's important to always check if your library is available first before relying on it

```
local font_renderer = client.get_font_renderer()
local player = client.get_player()
```

This one is pretty simple, but we're just storing some useful things in local variables, instead of grabbing them again and again

```
font_renderer:draw_string("X: " .. player.posX, 5,  5, 0xFFFFFF)
font_renderer:draw_string("Y: " .. player.posY, 5, 15, 0xFFFFFF)
font_renderer:draw_string("Z: " .. player.posZ, 5, 25, 0xFFFFFF)
```

Finally, the fun part, drawing things to the screen. `font_renderer` has an aptly named function called `draw_string` which, surprisingly enough, draws the specified string to the screen at the specified position and color. For a full list of what variables and functions are available to you, check the Adapters section of the wiki

Finally, save your file, and go ahead and launch Minecraft. If you did everything correctly, you should see something like the image below. If not, check your log. Consequence will do its best to tell you if anything goes wrong, and roughly what went wrong.

![](http://i.imgur.com/eLZ6D7p.png)

Hopefully this gives you a basic idea of how Consequence works. Be sure to check out the rest of the wiki for more in-depth information!