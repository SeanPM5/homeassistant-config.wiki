Balloob's comment in https://github.com/home-assistant/ui-schema/issues/153 suggested that there should be a icon coloring strategy, so I am trying to take a stab at it. Here is what I came up with. 

## Entity Row
When I thought about a more consistent strategy that would work for most cards and be easy for users to understand, I came to the conclusion the main problem here is entity-row. I would actually propose that **icon coloring be removed entirely from entity-row** and here are my reasons why:

### There's already a very colorful toggle switch with easy to distinguish states
Here is the toggle switch on the default theme and a variety of community themes (both light & dark ones). In all cases it's extremely easy to tell when the state is "on" (color) and when it's "off" (gray). 

![image](https://i.imgur.com/EizUPjP.png)![image](https://i.imgur.com/n7QYjeC.jpg)![image](https://i.imgur.com/1W1iMJL.jpg)![image](https://i.imgur.com/zuYy3G6.jpg)![image](https://i.imgur.com/rStdCCr.jpg)

This colored toggle already provides clear indication as to whether something is on or off. Having the icon _also_ change color feels unnecessary and a duplication of functionality. iOS equivalent of entity-row only changes toggle color and not the icon color ([pic](https://camo.githubusercontent.com/873a6d3e5c5a6ceea41a14a5dff9887a401a0941/68747470733a2f2f692e696d6775722e636f6d2f66543955676c692e706e67)) and I believe Android has same behavior. 

Not everything in entity row has a toggle switch though.

Now let's move on to binary_sensors. 


In the iOS settings app for example, when you enable the Airplane Mode toggle, the icon does not change color 

I think the yellow icon is kind of unnecessary in these cases. ((ADDRESS BINARY_SENSOR NOT HAVING A TOGGLE ISSUE...)

#### Special Uses

**Lights** - Me personally I don't care to see the light color there.

**Sun** - Anecdotal evidence, but it seems like majority of Home Assistant users are using either the bundled [Weather Forecast card](https://www.home-assistant.io/lovelace/weather-forecast/) or an alternative custom card like [Custom animated weather card for Lovelace](https://community.home-assistant.io/t/custom-animated-weather-card-for-lovelace/58338) to display their weather rather than having it in an entity-row. I think this can be dropped with no issues at all.
 

### It's confusing what gets colored and what doesn't
Here I have `binary_sensor.remote_ui` and `sensor.sean_wifi_status` that both have "sensor" in the entity_id and both display the exact same "Connected" text yet one of them has a colored icon and the other doesn't. I understand why it's like this, but for a newer user it can be confusing.

![image](https://i.imgur.com/KpDlqYn.png)

### It hurts legibility
I think the bright yellow icon **hurts legibility** in entity-row specifically, because we are dealing with tiny 24px icons. The main way to distinguish them is shapes, and it's a lot harder to quickly see the shapes when it's bright yellow on pure white. So I actually feel it has the opposite effect. 

![image](https://i.imgur.com/vg5w2Hk.png)![image](https://i.imgur.com/Oc7X3rf.png)

### Should be all or nothing
For the reasons I mentioned above, it needs to be all or nothing. Either color every icon that is in the "on" state (including input_booleans, automations, remotes, media_players, etc) or color none at all. 

## Entity Button
For entity-button though I consider it absolutely _essential_ to **always** color the icon when state = on because that's literally the only way to know whether something is on or off currently (except for a hold_action to show more-info window I suppose, but forcing users to do that just to see state of something seems really annoying).

## Glance
I think that for the Glance card it should similarly always be colored when state is on. 

It's not quite as essential as the entity-button card because the default behavior of this card has `show_state: true` so there's state text underneath the icon in most cases. 

BUT, the name of this card implies that it's to see information quickly at a glance. 

## TL:DR version
Everything gets standardized around on/off. All cards have the same behavior. There's no confusion. 