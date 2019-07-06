<h1 align="center">
  <a name="logo" href=""><a name="logo" href=""><img src="https://raw.githubusercontent.com/home-assistant/home-assistant-assets/master/logo-round-192x192.png" alt="Home Assistant Logo" width="192"></a> <img src="https://support.apple.com/library/content/dam/edam/applecare/images/en_US/social/thumbnail/ios12-shortcuts-app-icon_2x.png" alt="Shortcuts Logo" width="192"></a>
  <br>
  Home Assistant + Shortcuts
</h1>

This walkthrough should help you integrate Home Assistant and Shortcuts which opens the door to super powerful automations. I plan to write a walkthrough like this for the official Home Assistant Companion documentation, but this is just a quick temporary guide to help people for now.

**Before starting, install the iOS 13 Beta**. It's free, open to the public, and easy to do. Visit the [Apple Beta Software Program](https://beta.apple.com/sp/betaprogram/) from either an iPhone or iPad, sign in with your Apple ID, and enroll your device. This installs a very small "beta profile" on your device which allows you to get beta versions from the normal Software Update screen.

# Fire Home Assistant Webhooks from Shortcuts

**Part 1: Make the Automation in Home Assistant**

First you'll want to set up an automation that can receive webhooks. Here's the one I've made::

```
automation:
  - alias: 'Shortcuts Webhook Call Service'
    initial_state: 'on'
    trigger:
      platform: webhook
      webhook_id: shortcuts_call_service
    action:
      service_template: '{{ trigger.json.service }}'
      data_template:
        entity_id: '{{ trigger.json.entity_id }}'
```
If you don't have Home Assistant Cloud, your webhook URL would be something like this:
`https://your-ha-instance.url:8123/api/webhook/shortcuts_call_service`

If you're a Home Assistant Cloud subscriber there are directions here [configuring webhooks](https://www.nabucasa.com/config/webhooks/) on their site. Your URL would start with `https://hooks.nabu.casa/` 

Now that you have the webhook ready, time to make the shortcut.

**Part 2: Create the Shortcut**

If you're new to Shortcuts, the easiest way to get this set up is to simply install the shortcut I've created. iOS 13 users will first have to go to iOS Settings -> Shortcuts and toggle "Allow Untrusted Shortcuts" on. :star: **[GET THE SHORTCUT](https://icloud.com/)** :star: Once installed there is comments inside the shortcut explaining where to place the webhook URL and how to edit it.

Here are the manual instructions if you wish to recreate it. I recommend doing this since going through the process will give you a better understanding of how Shortcuts works.

1. Open Shortcuts app, and make sure you're on the first tab (My Shortcuts).
2. Press the "Create Shortcut" button at the very bottom (or the blue + button in top right corner). Now you'll see a screen that says "New Shortcut" with a button that says "Add Action" - press this button to begin.
3. At the top of the screen is a search bar that says "Search for apps and actions." Type in the word "Text" and it will start filtering and you'll see the word "Text". Simply press that to add it to your Shortcut as the first step. In this field you'll paste your webhook URL. 
4. Now press the big blue + button to add your next action. Following the same process listed in the step above, search for "Copy to Clipboard" and press it.
5. Now press the big blue + button again to add your next action, again following the same procedure. This time search for "URL" and add the "URL" action. Once this is added, tap the URL (by default it shows `apple.com`). Rather than typing in a new URL, you're going to look right above the keyboard, scroll this to the right a bit and select "Clipboard" option.
6. Now press the big blue + button again to add your last action. Search for "Get contents of URL" and add it. Once that's added, look for the "Show More" button on that action. By default the Method will be "GET" but you need to change it to "POST."

Now you're done. Name your Shortcut whatever you want and save. 

# Creating Shortcuts in Home Assistant iOS beta app
The other method is creating shortcuts directly in the iOS app. If you're unfamiliar with Shortcuts app and are more comfortable with Home Assistant, this might be an easier option for you. 

:warning: **Please be aware that this method will change in the upcoming iOS 2.1 app releasing later this year.**

1. In the iOS beta app, tap "App Configuration" in the sidebar and then select "Siri Shortcuts."
2. This page sort of resembles the Home Assistant "Services" page and gives you access to literally every service on your Home Assistant instance. You can run scripts, trigger automations, toggle input_booleans, whatever you can think of. For this example we're going to run an existing automation, so we'll pick the `automation.trigger` service.
3. On this screen you'll see a field for "Shortcut name" which. Tap on the `entity_id` to select your automation to run.
4. Once you've selected the automation `entity_id` from the list, press the "Add to Siri" button which will take you to a screen. This is going to be the name of your Shortcut and also how you can trigger it from Siri.

Now that you've created this Shortcut you can launch it in a number of ways - [by voice using Siri](https://support.apple.com/guide/shortcuts/run-shortcuts-with-siri-apd07c25bb38/ios) or by tapping on it inside the Shortcuts app or Today Widget, or by optionally [adding it to your Home Screen](https://support.apple.com/guide/shortcuts/run-shortcuts-from-the-ios-home-screen-apd735880972/ios). 

The real power is when you add this to other shortcuts via the "Run Shortcut" command (expand on this later).

# Launching Shortcuts through Lovelace UI

After you've created some Shortcuts, you can also launch them from within Home Assistant. Here's an example of how you'd launch a Shortcut using a standard weblink inside a Lovelace [Entities card](https://www.home-assistant.io/lovelace/entities/). Simply update the part after `?name=` with the name of your shortcut.

```
- type: weblink
  name: Run Shortcut
  url: "shortcuts://run-shortcut?name=Your Shortcut"
  icon: mdi:rocket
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

# Shortcuts Personal Automations + Home Assistant
Easily the best new feature of the new Shortcuts app in iOS 13 is the introduction of Personal Automations. Since Shortcuts is now a default app bundled into iOS, it has access to system-related functions. 

You can run automations based on time of day, location, when connecting or disconnecting to CarPlay, connecting to Wi-Fi networks, connecting to a specific Bluetooth device, starting or stopping an Apple Watch workout, stopping or snoozing an Alarm, opening specific apps, scanning NFC tags, and enabling Airplane Mode, Low Power Mode, or Do Not Disturb.

For this example we're going to run an existing Home Assistant Morning Routine automation after we stop our morning alarm. Here's how:

1. In the Shortcuts app go to the second tab titled "Automation" and press the blue + button in the top right, then select "Create Personal Automation" on that screen.
2. This is the page where you select your trigger. In this example we're going to pick the "Alarm" option.
3. You'll have a couple of self-explanatory options on this page: you can run this automation for *any* alarm (which you probably don't want), specific existing alarm(s), or just your wake-up alarm. You also choose whether you want this to run when the alarm is snoozed or stopped completely. For this example you'll probably want to pick when your wake-up alarm is stopped. Hit the "Next" button in the top right after making your selection.
4. Now you're taken to a screen where you define actions. Assuming that you've followed the above guides and created a Shortcut already, you can simply press "Add Action," search for the "Run Shortcut" action, and select your "Morning Routine" shortcut. If not follow the guides above for examples on how to create a Shortcut.
5. You're on the final screen now. This is more of an overview page, but it has one very important setting at the bottom. You're going to want to turn off the "Ask Before Running" toggle which will allow the shortcut to execute by itself (otherwise you'd have to tap on a notification to run it). 

Now when you stop your morning wake-up alarm on your iPhone, it will automatically run your Home Assistant morning routine automation. Pretty cool, right?

# NFC
Also new in Shortcuts for iOS 13 is NFC support. NFC stickers are affordable and tiny stickers that are typically the size of a US quarter. You hold your iPhone next to these stickers (much like how you would use Apple Pay) and it will run a Shortcut that you defined. 

**Buying NFC stickers**

NFC stickers are very cheap, typically no more than a dollar or two per sticker for the very best ones. If you don't mind waiting, you can get a pack of ten for $1 from AliExpress. Here's the [Amazon link](https://www.amazon.com/gp/product/B015UMPVNI/) for the stickers I use. This is a good time to mention that not all NFC stickers are created equally. For example, some work on metal surfaces and others do not (the ones I use **do not** work on metal surfaces). Think about how and where you plan to use these stickers and adjust your purchasing decision accordingly.

**Creating NFC automations**

This is done by creating a Shortcuts "Personal Automation" as described in the section above. Pick NFC, scan an NFC sticker and give it a name, then select what Shortcut you want to run.