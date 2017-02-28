API Preview
See one of:

* [All apps](#all-apps) 
* [All versions of the specific app](#all-versions-of-the-specific-app) 
* [Detail of the specific version of one app](#detail-of-the-specific-version-of-one-app) 

## All apps

path:
```
/apps/:platform/
```

params:
```
page: used to load more data, default to be 1.
count: used to load more data, default to be 10.
```

response:

```
[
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
    },
    {
        id: 3,
        guid: "baac66f0-0e7b-f72c-40e3-378aab26fd9b",
        bundleID: "com.jianshu.victor",
        version: "1.1.0",
        build: "1611251530",
        icon: "https://10.20.30.233:1234/icon/baac66f0-0e7b-f72c-40e3-378aab26fd9b.png",
        name: "Victor",
        uploadTime: "2016-11-26 20:47:43",
        platform: "ios",
        url: "itms-services://?action=download-manifest&url=https://10.20.30.233:1234/plist/baac66f0-0e7b-f72c-40e3-378aab26fd9b",
        changelog: "bug fix"
    }
]
```


## All versions of the specific app

path:
```
/apps/:platform/:bundleID/
```

params:
```
platform: ios or android
bundleID: app bundleID
page: 
count:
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
/apps/:platform/:bundleID/id/
```

params:
```
platform: ios or android
bundleID: app bundleID
id: see response of [/apps/:platform/:bundleID/](#All versions of the specific app)
```

response:

```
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
}
```

