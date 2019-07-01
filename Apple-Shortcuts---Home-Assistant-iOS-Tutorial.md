I plan to write a walkthrough like this for the official Home Assistant Companion documentation, but this is just a quick temporary guide to help people for now.

First make sure that you're on the iOS 13 beta (free and open to the public). The process for that is fairly simple - visit the [Apple Beta Software Program](https://beta.apple.com/sp/betaprogram/) from either an iPhone or iPad, sign in with your Apple ID, and enroll your device. This involves installing a small "profile" which allows you to get beta versions. Once this is installed your device restarts and then just head to Software Update to install.

# Fire Home Assistant Webhooks from Shortcuts
> **NOTE:** This guide is written for the iOS 13 developer beta 2 / public beta. There's numerous bugs in the Shortcuts app in this build so this particular section includes some workarounds.

1. Open Shortcuts app, and make sure you're on the first tab (My Shortcuts).
2. Press the "Create Shortcut" button at the very bottom (or the blue + button in top right corner). Now you'll see a screen that says "New Shortcut" with a button that says "Add Action" - press this button to begin.
3. At the top of the screen is a search bar that says "Search for apps and actions." Type in the word "Text" and it will start filtering and you'll see the word "Text". Simply press that to add it to your Shortcut as the first step. In this field you'll paste your webhook URL. 
4. Now press the big blue + button to add your next action. Following the same process listed in the step above, search for "Copy to Clipboard" and press it.
5. Now press the big blue + button again to add your next action, again following the same procedure. This time search for "URL" and add the "URL" action. Once this is added, tap the URL (by default it shows `apple.com`). Rather than typing in a new URL, you're going to look right above the keyboard, scroll this to the right a bit and select "Clipboard" option.
6. Now press the big blue + button again to add your last action. Search for "Get contents of URL" and add it. Once that's added, look for the "Show More" button on that action. By default the Method will be "GET" but you need to change it to "POST."

Now you're done. Name your Shortcut whatever you want and save. 

# Creating Shortcuts in Home Assistant iOS beta app
The other method is creating shortcuts directly in the iOS app. If you're unfamiliar with Shortcuts app and are more comfortable with Home Assistant, this might be an easier option for you. **Note however that this is planned to change for the 2.1 app release later this year**.

1. In the iOS beta app, open the sidebar and then select "App Configuration" towards the bottom, then select "Siri Shortcuts" on the next page.
2. This page resembles the Home Assistant "Services" page and gives you access to literally every HA service. You can run scripts, trigger automations, toggle input_booleans, whatever you want. For this example we're going to run an existing automation, so we'll pick the `automation.trigger` service.
3. On this screen you'll see a field for "Shortcut name" which 
4. Once you've selected the automation `entity_id` from the list, press the "Add to Siri" button which will take you to a screen. This is going to be the name of your Shortcut and also how you can trigger it from Siri.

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