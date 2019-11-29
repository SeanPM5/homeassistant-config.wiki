With iOS 13 or later, you can take advantage of the power of Siri Shortcuts to carry out Home Assistant tasks with a tap or by using voice commands. With Personal Automations you can combine ....

Explain what Shortcuts is (app by Apple etc), 

## collapsible markdown?

<details><summary>CLICK ME</summary>
<p>

#### yes, even hidden code blocks!

```python
print("hello world!")
```

</p>
</details>

## Getting Started - Creating Your First Shortcut

1. Open the Shortcuts app and tap the "My Shortcuts" tab
2. Tap the "Create Shortcut" button or the blue plus button in the upper-right corner to create a new shortcut.
3. Select or search the actions to use. From this screen you can either type "Home Assistant" in the search bar, or select it from Apps > Home Assistant. 
4. Tap the "Call Service" action
5. Enter the service data. For this you have two options.
    a. Dictionary
    b. JSON `{"entity_id":"switch.vizio_tv"}`
6. Press the "Next" button in the upper-right corner. On this screen you can give your Shortcut a name and icon.

[DOWNLOAD LINK BUTTON]

## Shortcuts Personal Automations

With Personal Automations, you can take things a step further. In the below example, we'll explain how to trigger a Home Assistant "morning routine" automation after tapping the stop button on your iPhone wakeup alarm.

1. Open the Shortcuts app and tap the "Automation" tab
2. Tap the blue "Create Personal Automation" button
3. You will be taken to a screen with various triggers, select one to continue. For this tutorial, select the "Alarm" trigger.
4. On the following screen you'll see the various options for the trigger you selected. The "Alarm" trigger allows it to be run when a specific alarm is snoozed or stopped. 
5. 

Now when your iPhone alarm clock wakes you up in the morning and you tap the "Stop" button, your Home Assistant morning routine automation will run. 

There are many other possibilities. If you have a home gym, you can start a workout on your Apple Watch and have it automatically start a playlist, turn on the fan, etc.

# Launching Shortcuts

After creating a Shortcut, you have numerous ways to launch them. 

* **Shortcuts App** - On the "My Shortcuts" tab, simply tap on the shortcut you want to run. If you have many Shortcuts, you can use the search bar at the top to quickly filter the list.
* **Siri / Voice** - Please be aware that this will override any standard Siri command.

* **Widget** - 
* **Add to Home Screen** - 
* **Add to Lovelace** - 

When you create a shortcut

After you've created some Shortcuts, you can also launch them from within Home Assistant. Here's an example of how you'd launch a Shortcut using a standard weblink inside a Lovelace [Entities card](https://www.home-assistant.io/lovelace/entities/). Simply update the part after `?name=` with the name of your shortcut.

```
- type: weblink
  name: Run Shortcut
  url: "shortcuts://run-shortcut?name=Your Shortcut"
  icon: mdi:layers
```

If you'd rather have a button instead, you can do this with the custom [Button Card](https://github.com/custom-cards/button-card).

```
- type: "custom:button-card"
  name: Shortcut Launcher
  color_type: card
  icon: mdi:rocket
  tap_action:
    action: url
    url: "shortcuts://run-shortcut?name=Your Shortcut"
```

Note that these Shortcuts URL's will only work while on your iOS device. Clicking on these links from a desktop computer will do nothing. 


## Shortcuts Gallery

Below is a list of pre-made Shortcuts, that should give you a good understanding of how things work. 

## Additional Help
Get additional help from this guide (link), and the /r/Shortcuts/ subreddit.

# Actions

## Call Service
You can call any service that shows up in the "Services" page <img src="https://www.home-assistant.io/images/screenshots/developer-tool-services-icon.png" width="24" height="24"> of Home Assistant. 

As an example, if you wanted to start your bedtime routine automation you would do the following:

1. In the Home Assistant mobile app, navigate to App Configuration -> Siri Shortcuts
2. Select `automation.trigger` from the list of Services.
3. Type "Bedtime" in the Shortcut name field at the top of the screen.
4. Select your `automation.bedtime_routine` from the entity_id picker.
5. Press the "Add to Siri" button.
6. Record a brief easy to remember voice phrase such as "it's bedtime" and press the "Done" button at the top.

It's that easy! Now when you say "Hey Siri, it's bedtime" Siri will trigger your bedtime routine automation without you even having to lift a finger.


## Fire Event

> Must be valid JSON. If no payload is provided, clipboard contents will be used.

## Get Camera Snapshot
Get a single still frame from the entity ID found on the clipboard and place it on the clipboard.

## Render Template
Render text found on the clipboard.

## Send Location
Send a location to Home Assistant. Will attempt to use clipboard contents as location, otherwise will use current location.

# Using Shortcuts

You can send a special push notification to your device, that when tapped, will open the Shortcut of your choosing and run it. Here's an example payload:

```yaml
---
data:
  shortcut:
    name: XCU
    input: text1
    text: soup1
```

The `input` key will be passed into the shortcut as well and accepts a dictionary.
