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
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        package: "https://xxx.com/cgi/files/playappstore/ed1caa8eae3993224b1ba664d9a0dcbb_app.ipa",
        size: "6 MB",
        platform: "ios",
        build: "580",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "Surge",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectId: "lCBhhdFRE2",
        changelog: "add feature"
    },
    {
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        package: "https://xxx.com/cgi/files/playappstore/ed1caa8eae3993224b1ba664d9a0dcbb_app.ipa",
        size: "6 MB",
        platform: "ios",
        build: "580",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "Surge",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectId: "lCBhhdFRE2",
        changelog: "add feature"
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
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        package: "https://xxx.com/cgi/files/playappstore/ed1caa8eae3993224b1ba664d9a0dcbb_app.ipa",
        size: "6 MB",
        platform: "ios",
        build: "580",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "Surge",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectId: "lCBhhdFRE2",
        changelog: "add feature"
    },
    {
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        package: "https://xxx.com/cgi/files/playappstore/ed1caa8eae3993224b1ba664d9a0dcbb_app.ipa",
        size: "6 MB",
        platform: "ios",
        build: "580",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "Surge",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectId: "lCBhhdFRE2",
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
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        package: "https://xxx.com/cgi/files/playappstore/ed1caa8eae3993224b1ba664d9a0dcbb_app.ipa",
        size: "6 MB",
        platform: "ios",
        build: "580",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "Surge",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectId: "lCBhhdFRE2",
        changelog: "add feature"
}
```

