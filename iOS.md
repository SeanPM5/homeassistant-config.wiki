
## Notifications
```
- service: notify.mobile_app_<your_device_id_here>
  data:
    title: "Home Assistant Online"
    message: "Home Assistant is up and running."
    data:
      url: "homeassistant://" #tapping the push notification brings you here
      push:
        category: "homeassistant" #actionable notification category
        thread-id: "system" #notification grouping
        badge: 0
      attachment:
        url: "https://is1-ssl.mzstatic.com/image/thumb/Purple114/v4/f8/a9/44/f8a94483-b898-5253-6856-0cd3715f65e0/source/1024x1024bb.jpg"
        content-type: jpg
        hide-thumbnail: false
      apns_headers:
        'apns-collapse-id': 'startup' #replace an existing notification with this same collapse-id
```


## Actionable Notifications
##

<details><summary>Collapsed Text:</summary>
<p>

Test
</p>
</details>