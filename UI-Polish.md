This is just a page to write down some ideas on polishing up the UI / UX. The vast majority of these things are relatively small tweaks and changes but would make a big difference to usability. Hopefully many of these issues can be resolved prior to Home Assistant 1.0. Even if my suggestions are not always the chosen one, hopefully I'll at least be able to identify some areas for improvement.

# Settings
The current design of the Settings page is kind of sterile, lots of plain text. Menu items should be easy to scan. Both iOS and Android use icons in their settings screen which help users more easily find what they're looking for.

![settings](https://cdn.discordapp.com/attachments/575894536203796480/580973729006485504/Settings.png)

Besides the addition of icons, here are other things that should be looked at:

* The current secondary descriptive text here doesn't add much value. Not saying to get rid of it necessarily, but at the very least the copy should be improved. It's also fairly inconsistent at the moment too - half of the descriptions end with periods and the other half don't.
* The users "Profile" page should be listed on this settings screen and with prominent placement too. I suspect that many people aren't even aware of being able to click on their initials in the sidebar.
* Now would be a good time to closely examine the settings screen, and experiment with the order and placement of menu items.
  * For example, I think that Automation and Script should be given more prominence. These are things that users continually return to the Configuration section for, yet they are listed near the very bottom more like an afterthought. I think that it should be in the same area as Integrations. Integrations, Automations, Scripts in that order.
  * Maybe "Entity Registry" and "Customization" should possibly be merged and renamed to "Entity Manager" perhaps? Then it's your one stop shop for all entity related stuff.
  * Maybe think about merging "Users" and "Persons" into one screen? I can imagine these different yet similarly named sections being very confusing to new people. Not sure if this would work, just throwing out an idea.

## General Settings
* "Configuration validation" and "Configuration reloading" (nouns) should be renamed to "Validate configuration" and "Reload configuration" (verbs). It's a minor change, but it means users can scan the page faster since they now only have to read the first word instead of the entire heading.

![image](https://i.imgur.com/1i4CggS.jpg)

* **Validation Card**
  * There's a mismatch between the card title and the button title. Ideally the verbiage should be consistent.
* **Reloading Card**
  * Reload Core button should be renamed to "Reload Customizations" instead as that more clearly describes what action is performed. I've seen a lot of questions where people add a sensor and then reload core and wonder why their sensor is not showing up etc.  
  * Could maybe think about using the outlined style button with a leading icon here? https://i.imgur.com/UiJA00r.jpg
* **Other Settings**
  * The map should not allow user to interact with it, if their configuration is in the yaml
  * Should the Home name / location stuff even be shown at all if the user has it configured via YAML? Having a grayed out UI with the `Editor disabled because config stored in configuration.yaml.` does not do too much for the user, except make them have to scroll more.
    * Maybe a "Don't Show Again" button in the top right corner of that message?
    * Maybe the `Editor disabled because config stored in configuration.yaml.` should be themeable? Or use `--accent-color` of the theme? [MOCKUP IMAGE](https://i.imgur.com/iY1y3ge.jpg) and also [MOCKUP #2](https://i.imgur.com/rZwEoAx.jpg).

## Home Assistant Cloud Settings
* The tooltips for exposed entities do not show entity id's. I have three TV's and they all just say "TV" and there's no way to differentiate.
* Should avoid abbreviated terms like "Config documentation" and instead use more user friendly terms like "Setup Help" or something like that.
* **Remote Control Card**
  * The Nabu Casa URL goes outside of the card width on mobile (issue #[2982](https://github.com/home-assistant/home-assistant-polymer/issues/2982))
  * There are two different style links inside cards on the HA Cloud view. "LEARN HOW IT WORKS" in the Remote Control card is all caps, the "Learn more about creating webhook-powered automations." is in normal case. I think the Remote Control one should follow the precedent set by Webhooks card and be normal case.
* **Alexa Card** ([see mockup](https://i.imgur.com/tcoxyv1.jpg))
  * Rather than text saying "To activate, search in the Alexa app for the Home Assistant Smart Home skill", can make things easier and simply [provide a link directly to the skill](https://skills-store.amazon.com/deeplink/dp/B0772J1QKB?deviceType=app&share&refSuffix=ss_copy) like with the Google Assistant card.
  * There should also be a "Manage Entities" button that takes you to [Amazon's Alexa website](https://alexa.amazon.com/spa/index.html#appliances) where you could discover new devices or forget all devices.
  * Remove the "_This integration requires an Alexa-enabled device like the Amazon Echo_" text because the description already makes that clear.
  * My above mockup could use some refinement still, in the description area mostly, but it's better imo.
* **Google Assistant Card**
  * Remove the "_This integration requires a Google Assistant-enabled device like the Google Home or Android phone_" text because the description already makes that clear.
  * Improve the UI for Secure Device Pin. The grayed out placeholder text of "Secure devices disabled" almost makes it look like you cannot click inside the field to set one.
* **New Features**
  * **Cheat Sheet** - Would be handy to have some kind of "Cheat Sheet" view that would tell the user various voice commands they can use in their setup. For example if the user exposes their nursery camera to Google it'd say something like: You can now use the following commands: `Is the nursery cam on?`, `Show nursery camera`, `What's on the nursery camera?`, `Show nursery camera on Living Room TV` and so forth. The [Hass.io Google Assistant Skill](https://assistant.google.com/services/a/uid/00000091fd5fb875?hl=en-US) has a UI for this already kinda. This feature adds a lot of value because many people don't know all the commands.

## Entity Registry Settings
* There should be an "info" button where you can bring up the `more-info` panel. Often on this screen people will be coming here to clean up duplicate entities and such, and it would be helpful to see which one is the last updated.

## Users Settings
* **New Feature: Invite by Email** - when adding a new user, there should be an "invite by email" option as well. The email could explain what Home Assistant is, offer links to the official iOS and Android apps, etc. The invited user would feel more comfortable because they get to actually pick their username and password etc.
* System generated users need to be filtered / separated here.

## Persons Settings
* There needs to be a more clear designation between actual real user accounts and system generated user accounts. Currently, when adding a new person you see system accounts like "Hass.io", "Home Assistant Cloud", "Legacy API password user" and others. These should all be filtered out. (issue #[22372](https://github.com/home-assistant/home-assistant/issues/22372))

## Hass.io Updates
* When a beta version is in the update prompt, it should link to the relevant beta release notes website (see [issue #3226](https://github.com/home-assistant/home-assistant-polymer/issues/3226))

## Z-Wave Settings
Oh boy, where to start...

* Right off the bat there's an icon overlapping the main heading of the page when on mobile devices ([pic](https://i.imgur.com/XhfgjEa.jpg)).
* Another bad first impression is that the introductory text on the left kind of has a downer tone. "You won't get feedback on whether the command succeeded" and you can "try to figure out."
* Z-Wave Node Management section:
  * In just three lines there's three different spellings of Z-Wave: "zwave", "z-wave", and "Z-Wave" ([see pic](https://i.imgur.com/hZvTCbw.png))
* **Node config options card** - What does this do? No descriptive text at all.
* Could use a "learn more" link to the Z-Wave Docs, like script/automation editor has.

### OZW Log
This is such an important part of the page, with almost every single option referencing it in some way, yet it feels very detached and not integrated well.The log needs to be better integrated like the Hass.io System Log and the Dev Info Log. 

Heck, it's never even really explained what "OZW" even stands for. 


# Profile Page
* "Change Password" and "Multi-factor Authentication Modules" should be merged into a single "Password & Security" card.
  * The 2FA stuff could use some descriptive text. What is the benefit, why people should enable it etc.
* "Refresh Tokens" section should have a way to easily clear out old login sessions, a "Log out of all other sessions" button or something. I had like more than two dozen from months ago that had to be tediously removed one by one.
* The Push Notifications toggle is extremely close to the Log Out button on mobile ([pic](https://i.imgur.com/CqPg86v.png)). Could easily imagine accidental taps.

# Notifications
* Long text goes outside of width (#3160)
* Badge doesn't work when 2+ characters long (#3082)


# New Features / Enhancements

## Map Previews
Anywhere that coordinates are displayed, it would be helpful to display a small embedded map with pin marker. This makes the user feel much more comfortable knowing they've entered the data correctly and the location is correct. With a map preview, any errors would be spotted and corrected right away.

Places this would be used include:
* Your home zone under Configuration -> General
* Adding Zones via the UI
* More info panels on device trackers

![more-info-enhanced-view](https://i.imgur.com/0xA8fUV.jpg)

## Permission Manager
Currently there's users and admins, with user accounts having more limited functionality (no renaming, no admin panels etc). But there should also be more fine-grained control. You might want a user account that cannot view cameras, or cannot control climate, or mess with your garage doors and smart locks, media players too. This stuff would still be displayed in the UI, but in a disabled state. 

Here is a mockup of how it might look when cameras are restricted on a users account.
![disabled-camera](https://i.imgur.com/SqT1bq9.jpg)

You also might want to allow a user access to a certain Hass.io Ingress panel (say Pi-Hole so they can temporarily disable adblocking / whitelist a site) but restrict access to others like Configurator. 

## Icon Picker
