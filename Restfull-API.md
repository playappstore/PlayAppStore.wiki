API Preview
See one of:

* [All records](#all-records) 
* [All versions of the specific record](#all-versions-of-the-specific-record) 
* [Detail of the specific version of one app](#detail-of-the-specific-version-of-one-record) 

## All apps

path:
```
/records/:platform/
```
method: get

params:
```
page: used to load more data, default to be 1.
count: used to load more data, default to be 10.
```
schema: 

```
const AppRecordSchema = {
  name: 'AppRecord',
  primaryKey: 'bundleID',
  primaryKey: 'platform',
  properties: {
    bundleID:  'string', // 
    platform: 'string', // ios or android
    version: 'string',
    name: 'string',
    icon: 'string', // icon path
    createdAt: {type: 'date',  default: new Date()},
    updatedAt: {type: 'date',  default: new Date()},
  }
};
```

response example:

```
[
    {
        icon: "https://xxx.com/cgi/files/playappstore/a0ab29fe812a0582b6dd355e8dcaac66_icon.png",
        platform: "ios",
        bundleID: "com.playappstore.ios",
        version: "1.2.6",
        name: "PlayAppStore",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
    }
]
```


## All versions of the specific record

path:
```
/records/:platform/:bundleID/
```

params:
```
platform: ios or android
bundleID: app bundleID
page: 
count:
```

schema:

```
const AppInfoSchema = {
  name: 'AppInfo',
  properties: {
    objectID: 'string',
    bundleID:  'string', 
    version: 'string',
    build: {type: 'string', optional: true}, // build version 
    name: 'string', // app name
    icon: 'string', // icon path
    size: 'string', // package size
    package: 'string', // package download url
    platform: 'string', // ios or android
    manifest: {type: 'string', optional: true}, // ios only, for itms-service download 
    createdAt: {type: 'date',  default: new Date()},
    updatedAt: {type: 'date',  default: new Date()},
  }
};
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
        name: "PlayAppStore",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectID: "lCBhhdFRE2",
    }
]
```


## Detail of the specific version of one app

path:
```
/apps/:platform/:bundleID/:objectID/
```

params:
```
platform: ios or android
bundleID: app bundleID
objectID: see response of [/apps/:platform/:bundleID/](#All versions of the specific record)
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
        name: "PlayAppStore",
        manifest: "itms-services://?action=download-manifest&url=https://xxx.com/cgi/files/playappstore/dba3b8134109321ae13d9f0811a8e75d_manifest.plist",
        createdAt: "2017-03-20T12:45:49.748Z",
        updatedAt: "2017-03-20T12:45:49.748Z",
        objectID: "lCBhhdFRE2",
        changelog: "add feature"
}
```

