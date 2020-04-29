> This page is intended to rethink the current Automation Editor in Home Assistant. It's very much an early work in progress / brainstorming session at the moment. After I get things mostly figured out I'll create some mockups and detailed explanation of how everything would work, but that's the best I can do without any programming or webdev experience. Hopefully I come up with some good ideas that motivates someone much smarter than me into making this a reality.

# Automation Editor Revamp
It would be extremely hard to fully satisfy both novice and advanced users at the same time, so it's important to pick a certain target audience to focus on (at least initially). 

And it makes a lot more sense to **focus on making things as simple as possible for novice users** in my opinion. More experienced users already have a wide range of options to choose from like YAML, Node-RED, and AppDaemon among others. But for beginners there's a very steep learning curve and no good options.

Although the focus will be on simplicity, I think it's possible to satisfy the more advanced users too by having a button or tab that shows a raw YAML output. So the more experienced users could use this tool to quickly build out their automations, copy the YAML output, and then just put the finishing touches on it in their text editor of choice.

## Core Goals
**Simplicity is key**
1. The user should never be asked to enter JSON, Jinja templates, or YAML. This is the job of the UI editor to solve.
2. The "Developer Tools" section in the sidebar should be exactly that, developer tools. The current editor forces you to be familiar with the States panel at the very least. This new one is going to hopefully retrieve all available states for an entity.
3. Minimize any text entry period. The most a user should ever have to type is a few characters before the auto-suggest kicks in. This makes for a nicer mobile experience, and it eliminates any possibility of errors/typos. The Automation Editor should use the full toolbox of available UI elements - checkboxes, dropdowns, toggles, radio buttons, chips, sliders, etc. 
3. Simplify or de-emphasize technical jargon when possible. Avoid terms like geolocation, geofence, etc. The reason IFTTT was so successful is because literally everyone can understand the simple "if this, then that" terminology.
4. Remove all the descriptive text and links on the left. A simple straightforward UI shouldn't need so much explanations.
5. Maybe experiment with a handful of pre-made automation templates where the automation is more or less done and the user just fills in some fields MadLibs style? Use [Chips](https://material.io/design/components/chips.html)?

<hr>

## Triggers
One of the friction points for beginners is that they might know what they want to automate, but it can be difficult to transfer that into Home Assistant lingo. For example the user might know they want to turn on the lights when motion is detected but it's not immediately obvious that they should select the "State" dropdown, find the `binary_sensor.living_room_motion` entity, and type `from: off` `to: on`. And this is one of the more easier examples since it's just on/off - once you start getting into the various states of an entity, things become significantly harder. 

So it would be very helpful if the triggers section focused more on common use cases. Not only does it eliminate a lot of confusion but it also provides some inspiration too.

Heading: _When this happens..._
* **Location Event**
  * Leaving or arriving at home
  * Leaving or arriving at a zone
* **Time of Day**
  * At sunrise or sunset
  * At time of day
* **State**
  * Motion detected
  * Door opened
  * Light turned on
  * Device turned on
  * Temperature is above or below
  * Battery falls below threshold
* **System**
  * Home Assistant startup or shutdown


UI: Display a small info icon next to the dropdown that will allow user to see `more-info` panel. This way they can determine whether it's the right entity they want, and see the available states to use in automation. Or better yet, if all available states can be retrieved (leverage recorder or something?). 

Another idea here, that I'm kind of iffy about, is hiding things that the user doesn't have. If user doesn't have any motion sensors inside their HA instance, it wouldn't display the "Motion Detected" trigger for example. This would make the UI even more simpler, but on the other hand it might be useful to show the user that they _can_ do certain things after buying the appropriate hardware. So it's sort of a tradeoff. Maybe display it but in a grayed out / disabled state.

## Conditions
Heading: _Under the condition... (optional)_

* **Time of Day**
  * Specific Times (Start / End)
  * During the day
  * At night
* **Presence** (this will use `person` component)
  * I'm at home
  * I'm not at home
  * Somebody is at home
  * Nobody is home
* **Weekday**

Improve: Current Editor does not support "OR" conditions, just "AND" this can be fixed.

Improve: Merge `Sun` and `Time` into one `Time of Day` condition.

## Actions
Heading: _Home Assistant should perform the following actions..._

Currently, the majority of automation actions performed in Home Assistant have to go through the "Call Service" type. Then you get a dropdown with dozens, potentially hundreds of choices. It's overwhelming and can be confusing. For example there's a `media_player.play_media` service and a `media_player.media_play` service - which one do I use? By the time you figure this stuff out, you might've forgotten what you were attempting to automate in the first place.

This proposal makes things significantly easier by grouping things in a logical way and optimizing the UI for these most common use cases. There would still be the ability to call any service, but it would be listed at the very bottom as more of a last resort.

| Icon | Action Category | Services |
| :--- | :--- | :---: |
| ![alarm-icon](https://i.imgur.com/9a0s9sC.png) <!--`mdi:shield-home`--> | **Change Alarm Status**<br>Trigger, Disarm, Arm Away, Arm Home, Arm Night, Custom Bypass. | 6 |
| ![light-icon](https://i.imgur.com/1oxzUWU.png) <!--`mdi:light`--> | **Control a Light**<br>Turn on, off, or toggle a light. | 3 |
| ![fan-icon](https://i.imgur.com/NBQXJFM.png) <!--`mdi:fan`--> | **Control a Fan**<br>Turn on, off, or toggle a fan. | 3 |
| ![toggle-icon](https://i.imgur.com/x75na9R.png) <!--`mdi:toggle-switch`--> | **Control an Input Boolean**<br>Turn on, off, or toggle an input boolean. | 3 |
| ![media-icon](https://i.imgur.com/zQoQ5yS.png) <!--`mdi:cast`--> | **Control a Media Player**<br>Turn on, off, play, pause, stop, adjust volume, mute. | 7 |
| ![camera-icon](https://i.imgur.com/n03Sddx.png) <!--`mdi:camera`--> | **Control a Camera**<br>Play or record camera stream, take snapshot, enable or disable motion. | 5 |
| ![notification-icon](https://i.imgur.com/0FieYL7.png) <!--`mdi:bell-ring`--> | **Notify Me**<br>Send a notification to you or a family member using any notify service. | ? |
| ![voice-icon](https://i.imgur.com/e5Kl6er.png) <!--`mdi:voice`--> | **Say something**<br>Send a TTS (text to speech) message to a supported media_player. | 1 |
| ![automation-icon](https://i.imgur.com/mby8aqf.png) <!--`mdi:robot`--> | **Trigger an Automation** | 1 |
| ![script-icon](https://i.imgur.com/xbKck9o.png) <!--`mdi:script-text-outline`--> | **Run a script** | 1 |
| ![scene-icon](https://i.imgur.com/I88a0Qw.png) <!--`mdi: palette `--> | **Set a scene** | 1 |
| ![call-service-icon](https://i.imgur.com/6IAYXN5.png) <!--`mdi:wrench`--> | **Call any service**<br>Advanced option that lets you run any Service not listed above. | 1 |
| ![home-assistant-icon](https://i.imgur.com/AvjXX11.png) <!--`mdi:home-assistant`--> | **Control Home Assistant**<br>Restart, Shut down, Update Entity, Snapshot, etc... | X |

Need feedback on: 
* Add Counters and Timers here?
* 

**Action** (groupings of various services)
* Turn on, off, or Toggle a Switch
* Adjust thermostat
* Control Home Assistant (set theme, restart, purge recorder, hassio snapshot)

**Other**
* Delay for...
* Wait until...
* Under the Conditions... (would benefit from the improvements to Conditions section above, use same type of UI)

Here's an example of how it would look:
![automation editor actions](https://i.imgur.com/GNsRacJ.png)

The example mockup above combines **eighteen different services** into a very clean and organized list of just four items.
* There are nice icons that allow you to quickly scan the list and find what you're looking for. These icons would use theme `primary-color` as the background color. In this example it's using the default theme which is blue, but here's some [more examples](https://i.imgur.com/cwpqZNd.png) of various colors.
* Not only is it more readable in plain english, but also solves some discoverability issues. For example `camera.play_stream` and `stream.record` are related services, but they're on far opposite ends of the Services list. This UI combines them into a relevant group.
* Although this pic has info buttons that can be hovered over for tooltips, I don't think they're needed as it's rather self explanatory already.

**Step 2**: After selecting the category, you then select the entity from a dropdown list. This will be filtered to only show relevant entities - for example if you select "Control a Light" it would only show entities prefixed with `light.*` and so forth.

**Step 3**: Lastly you select the specific action to perform. These would be radio selects or something similar, really simple layout. Print the "Friendly Name" inside here if there is one.

![input boolean controls](https://i.imgur.com/NvjcHD0.gif)

<hr>

# New Features

### Initial State
There will be an "Initial State on Startup" option that you can toggle on or off. Right now there's no way of doing so through the Automation Editor.

### Icon
User can set an icon in the Editor now. This would appear by the name field.

### Testing Automations
One of the more tedious parts of creating automations even for experienced users is actually _tweaking them_ until they're working as expected. The user might need to make a very minor adjustment like tweaking the value of a `delay` command but that involves saving, editing, reopening, reloading automations etc which can take quite a long time. There could be a much easier way.

At the very bottom of the page would be a `TEST AUTOMATION` button where the user could test run their automation prior to saving it.


This would essentially be the same as running something on the "Services" page or the `TRIGGER` button on the more-info panel, but the benefit is that user doesn't have to save and then re-edit. I don't think it's necessary, but maybe even display some kind of helper window similar to Harmony Remotes where the user is asked to choose "Everything Works Fine" and "Something Needs Fixing" or something similar. 

# Sharing Automations

_reword this a lot, just jotting down jumbled thoughts atm_

One of the biggest features of this overhaul is that it will be built with sharing of automations in mind. Home Assistant has an amazing community that likes to help each other, and this feature will make it even easier to do so.

First, let's take a look at the two main problems with sharing code at the moment.
* **Sharing Code** - Not everyone understands how to properly format code when sharing it. Which is why...
  * Home Assistant's [Community Forums](https://community.home-assistant.io/) has an obnoxiously large animated gif at the top of every page. And people _still_ don't follow those instructions much of the time.
  * Home Assistant's Discord server has `HassBot` which tells people how to format code using backticks or that they pasted a message that was over 15 lines, and so forth. 
* **Using Shared Code** - the other problem is importing code that someone shared into your setup.
  * Users have to figure out where to place those automations, how to indent them, etc.

And now, the solution to those problems.

Every automation would have a Share icon/button located at the top of the page just after the automations name. This would essentially create a link that other users can import directly into their Home Assistant instance with a single click.

Another cool thing that would be possible, is that when setting up an integration through the UI (Config Flow) you could have an option to automatically add some automations (do a mockup of this). So the developers of the integration could basically build. 

Since everyones entities are going to be unique, it would replace the entity ID's with a variable type thing. When clicked on you select your own entity_id to be there.

**Why this is awesome**:
* In the documentation you could have clickable buttons/links that beginners can add the automations to their setup.
* Every link that gets shared is also promoting Home Assistant, and the Home Assistant apps.

# UI Ideas
Card based UI

Each trigger would have a number, so it's clear which order things run in.

![1](http://services.google.com/fh/files/emails/crosssell_contesnt_number1.png)
![2](http://services.google.com/fh/files/emails/crosssell_contesnt_number2.png)
![3](http://services.google.com/fh/files/emails/crosssell_contesnt_number3.png)

Look into using Action Chips.

![image](https://storage.googleapis.com/spec-host-backup/mio-design%2Fassets%2F1gD9PUGah3V2AZ3CqSvFdsns3QiXGCM5t%2Fchips-types-action-outlined.png)

Explanatory tooltips on hovering over a question mark (help) or "i" (info) icon. This will allow a more clean and minimal UI with just as much, if not more, helper text and links. 
![image](https://i.imgur.com/DFB33FR.png)


Gradient similar to this on the input_number slider for battery level (red represents low battery obviously, green high battery):

```
.gradient {
  background-image:
    linear-gradient(
      to right, 
      red, 
      #f06d06, 
      rgb(255, 255, 0), 
      green
    );
}
```

![gradient](https://i.imgur.com/D0Iz1GO.png)

and do a similar one for weather slider (blue for cold, red for hot)