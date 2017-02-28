API Preview
See one of:

* [All apps](#all-apps) - all apps
* [All versions of the specific app](#all-versions-of-the-specific-app) - all versions of
* [Detail of the specific version of one app](#detail-of-the-specific-version-of-one-app) - detail

## All apps

path:
```
/apps/:platform/:bundleID/:page
```

params:
```
:platform: ios or android
:bundleID: app bundleID
:page: 分页，默认1
```

response:

```
[
    {
        id: 5,
        guid: "a8573b7a-18bc-1925-f2b4-8842db2153aa",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/a8573b7a-18bc-1925-f2b4-8842db2153aa.png",
        name: "Hugo",
        uploadTime: "2016-11-26 21:00:51",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/a8573b7a-18bc-1925-f2b4-8842db2153aa",
        changelog: "add feature"
    },
    {
        id: 6,
        guid: "46269d71-9fda-76fc-3442-a118d6b08bf1",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/46269d71-9fda-76fc-3442-a118d6b08bf1.png",
        name: "Hugo",
        uploadTime: "2016-12-01 20:50:05",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/46269d71-9fda-76fc-3442-a118d6b08bf1",
        changelog: "add feature"
    }
]
```


## All versions of the specific app

path:
```
/apps/:platform/:bundleID/:page
```

params:
```
:platform: ios or android
:bundleID: app bundleID
:page: 分页，默认1
```

response:

```
[
    {
        id: 5,
        guid: "a8573b7a-18bc-1925-f2b4-8842db2153aa",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/a8573b7a-18bc-1925-f2b4-8842db2153aa.png",
        name: "Hugo",
        uploadTime: "2016-11-26 21:00:51",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/a8573b7a-18bc-1925-f2b4-8842db2153aa",
        changelog: "add feature"
    },
    {
        id: 6,
        guid: "46269d71-9fda-76fc-3442-a118d6b08bf1",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/46269d71-9fda-76fc-3442-a118d6b08bf1.png",
        name: "Hugo",
        uploadTime: "2016-12-01 20:50:05",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/46269d71-9fda-76fc-3442-a118d6b08bf1",
        changelog: "add feature"
    }
]
```


## Detail of the specific version of one app

path:
```
/apps/:platform/:bundleID/:page
```

params:
```
:platform: ios or android
:bundleID: app bundleID
:page: 分页，默认1
```

response:

```
[
    {
        id: 5,
        guid: "a8573b7a-18bc-1925-f2b4-8842db2153aa",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/a8573b7a-18bc-1925-f2b4-8842db2153aa.png",
        name: "Hugo",
        uploadTime: "2016-11-26 21:00:51",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/a8573b7a-18bc-1925-f2b4-8842db2153aa",
        changelog: "add feature"
    },
    {
        id: 6,
        guid: "46269d71-9fda-76fc-3442-a118d6b08bf1",
        bundleID: "com.jianshu.Hugo",
        version: "2.11.4",
        build: "1608051045",
        icon: "https://10.20.30.233:1234/icon/46269d71-9fda-76fc-3442-a118d6b08bf1.png",
        name: "Hugo",
        uploadTime: "2016-12-01 20:50:05",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/46269d71-9fda-76fc-3442-a118d6b08bf1",
        changelog: "add feature"
    }
]
```

