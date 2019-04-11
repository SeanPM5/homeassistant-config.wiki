
## Notifications
```
      - service: notify.mobile_app_sean_s_iphone_xs
        data:
          title: "Home Assistant Online"
          message: "Home Assistant is up and running."
          data:
            url: "homeassistant://" # clicking the notification will launch Home Assistant
            push:
              category: "homeassistant"
              thread-id: "system" # notification grouping - anything with this same thread-id will be grouped together
              badge: 0
            attachment:
              url: "https://is1-ssl.mzstatic.com/image/thumb/Purple114/v4/f8/a9/44/f8a94483-b898-5253-6856-0cd3715f65e0/source/1024x1024bb.jpg"
              content-type: jpg
              hide-thumbnail: false
            apns_headers:
              'apns-collapse-id': 'startup' # this will replace an existing duplicate push notification
```


## Actionable Notifications
##

<details><summary>Collapsed Text:</summary>
<p>

Test
</p>
</details>