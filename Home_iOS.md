# iOS SDK Introduction

<a name="Environment"></a>
## 1. SDK Preparation

<a name="Environment-API_KEY"></a>
## 1.1 - Set up the API_KEY
Please add the API_KEY in AppDelegate.m
``` objc
+ (void)setIdentifier:(NSString *)identifier;
```

|   Param    | Description |
| ---------- | ----------- |
| identifier | 32 bytes    |

**Example:**

``` objc
//  AppDelegate.m

#import "AppDelegate.h"
@import Library_FNCamera;

@interface AppDelegate ()
@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [FNRemoteCamera setIdentifier:@"abcdefghijklmnopqrstuvwxyzabcdef"];
    return YES;
}

@end

```

<a name="FNRemoteCamera"></a>
## 2. Camera Control - FNRemoteCamera
FNRemoteCamera handle the control of camera connection, disconnection, settings and etc. One FNRemoteCamera object could control a camera separately

<a name="FNRemoteCamera-GeneralConstants"></a>
### General parameters

``` objc
static const NSUInteger REMOTECAMERA_DEFAULT_TIMEOUT = NSIntegerMax;
```

### Constraint
- Don't call return API in main thread

**Please don't**

``` objc
// Main thread
NSDictionary *response = [_remoteCamera startRecord];
```

**Instead of**

``` objc
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    // none main thread
    NSDictionary *response = [_remoteCamera startRecord];
});
```

<a name="FNRemoteCamera-setCustomTimeout"></a>
## 2.1 - setCustomTimeout
Set default timeout values to all APIs 

``` objc
// Could call in any thread 
- (void)setCustomTimeout:(NSUInteger)millis;
```

| Param  |   Description   |       Unit      |
| ------ | --------------- | --------------- |
| millis | default timeout | millisecond(ms) |

<a name="FNRemoteCamera-setDelegate"></a>
## 2.2 - setDelegate
Monitor the camera notification and the status return

``` objc
// Could call in any thread 
@property (nonatomic, weak) id<FNListenerDelegate> delegate;
```

|  Param   |                       Description                       |
| -------- | ------------------------------------------------------- |
| delegate | Instantiation [FNListenerDelegate](#FNListenerDelegate) |

**Example:**

``` objc
// Implement FNListenerDelegate

// Could call in any thread 
[_remoteCamera setDelegate:self];
```

<a name="FNRemoteCamera-isCommandReady"></a>
## 2.3 - isCommandReady
Check whether the command has been returned and could allow to send the next command

``` objc
// Could call in any thread 
- (BOOL)isCommandReady;
```

<a name="FNRemoteCamera-connect"></a>
## 2.4 - connect
Connect to the camera and get the basic information of the camera, disconnect with the camera when camera is not in use.  Please refer to [disconnect](#FNRemoteCamera-disconnect)

``` objc
// Call in none main thread
- (NSDictionary *)connect:(NSString *)ip isLiveMode:(BOOL)isLiveMode;
- (NSDictionary *)connect:(NSString *)ip isLiveMode:(BOOL)isLiveMode timeout:(NSUInteger)millis;
- (NSDictionary *)connect:(NSString *)ip secret:(NSData *)secret isLiveMode:(BOOL)isLiveMode;
- (NSDictionary *)connect:(NSString *)ip secret:(NSData *)secret isLiveMode:(BOOL)isLiveMode timeout:(NSUInteger)millis;
```

|   Param    |                                          Description                                           |       Unit      |
| ---------- | ---------------------------------------------------------------------------------------------- | --------------- |
| ip         | Camera ip                                                                                      |                 |
| secret     | Encrypt the connection information, default is nil                                             |                 |
| isLiveMode | Whether to enable the LiveStreaming, the default is YES                                        |                 |
| millis     | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|               Key (NSString *)              | Value Type |                          Description                          |    Note    |
| ------------------------------------------- | ---------- | ------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)   | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                           |            |
| platform                                    | NSString * | Camera platform                                               |            |
| chip                                        | NSString * | Chip                                                          |            |
| api_ver                                     | NSString * | API version                                                   |            |
| fw_ver                                      | NSString * | FW version                                                    |            |
| model                                       | NSString * | Model                                                         |            |
| brand                                       | NSString * | Brand                                                         |            |
| root_path                                   | NSString * | Root path                                                     | (Optional) |
| sdk_ver                                     | NSString * | FNCamera SDK version                                          |            |
| ...                                         | id         | Other information                                             | (Optional) |
| [KEY_SETTINGINFOS](#FNConstants-GeneralKey) | NSArray *  | [Default settings menu](#FNRemoteCamera-connect-SettingInfos) |            |

<a name="FNRemoteCamera-connect-SettingInfos"></a>
**Default settings menu (NSArray<NSDictionary<NSString \*, id\> \*\> \*)**

|                   Key (NSString *)                  | Value Type |                               Description                                |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------------ | ---------- |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | NSString * | Setting name                                                             |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | NSString * | Current setting value                                                    |            |
| [KEY_OPTIONS](#FNConstants-GeneralKey)              | NSString * | Setting options [(Note2.4.1)](#FNRemoteCamera-connect-Note2.4.1)         |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | NSString * | Setting permission [(Note2.4.2)](#FNRemoteCamera-connect-Note2.4.2)      | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | NSString * | Length limitation [(Note2.4.3)](#FNRemoteCamera-connect-Note2.4.3)       | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | NSString * | Character limitation [(Note2.4.4)](#FNRemoteCamera-connect-Note2.4.4)    | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | BOOL       | Allow password is empty [(Note2.4.5)](#FNRemoteCamera-connect-Note2.4.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.4.1"></a>
**Note2.4.1:** &ensp;If there is more than one option, each option is separated by ";"; if there are multiple definitions, each definition is separated by "|"; if it is a date, the date format is "yyyy-MM-dd HH: mm: ss".  
<a name="FNRemoteCamera-connect-Note2.4.2"></a>
**Note2.4.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.4.3"></a>
**Note2.4.3:** &ensp;"8-32" means that this setting only allows to input a minimum of 8 characters and a maximum of 32 characters. "1-32 | 8-32" means that this setting has two parameters with the same rule. 
<a name="FNRemoteCamera-connect-Note2.4.4"></a>
**Note2.4.4:** &ensp;"abc123" means that only allows to input "a", "b", "c", "1", "2", "3" in this setting. "abc123 | def456" means that this setting has two parameters with the same rule.  
<a name="FNRemoteCamera-connect-Note2.4.5"></a>
**Note2.4.5:** &ensp;YES means follow the rule [Note2.4.3](#FNRemoteCamera-connect-Note2.4.3) and also allows to input empty string.

**Example:**

``` objc
// Could call in any thread 
FNRemoteCamera *_remoteCamera = [[FNRemoteCamera alloc] init];
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera connect:@"192.168.42.1" isLiveMode:YES];
response:
@{
    @"errorCode": @0,
    @"platform": @"ambarella",
    @"chip": @"A12",
    @"api_ver": @"3.0.0",
    @"fw_ver": @"20180101",
    @"model": @"ambarella",
    @"brand": @"ambarella",
    @"root_path": @"/tmp/DCIM/",
    @"sdk_ver": @"v1.0.100",
    @"settinginfos":
        @[
            @{
                @"type": @"video_audio",
                @"param": @"on",
                @"options": @"off;on;",
                @"permission": @"settable"
            },
            @{
                @"type": @"camera_free",
                @"param": @"1048576",
                @"options": @"",
                @"permission": @"readonly"
            },
            @{
                @"type": @"format",
                @"param": @"",
                @"options": @"",
                @"permission": @"setonly"
            },
            @{
                @"type": @"wifi",
                @"param": @"TestWiFi|00000000",
                @"options": @"ssid|password",
                @"permission": @"settable",
                @"limit_length": @"1-32|8-32",
                @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
                @"allow_empty_password": @(YES)
            },
            @{
                @"type": @"wifi_ssid",
                @"param": @"TestWiFi",
                @"options": @"",
                @"permission": @"settable",
                @"limit_length": @"1-32",
                @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
            },
            @{
                @"type": @"wifi_password",
                @"param": @"00000000",
                @"options": @"",
                @"permission": @"settable",
                @"limit_length": @"8-32",
                @"limit_character": @"1234567890",
                @"allow_empty_password": @(YES)
            },
            @{
                @"type": @"camera_clock",
                @"param": @"2018-01-01 00:00:00",
                @"options": @"yyyy-MM-dd HH:mm:ss",
                @"permission": @"settable"
            }
        ]
}
```

<a name="FNRemoteCamera-disconnect"></a>
## 2.5 - disconnect
Disconnected with camera

``` objc
// Call in none main thread
- (NSDictionary *)disconnect;
- (NSDictionary *)disconnect:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera disconnect];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-sendCommand"></a>
## 2.6 - sendCommand
Send customized commands. The SDK will return the original content if the command is sent successfully, 

``` objc
// Call in none main thread
- (NSDictionary *)sendCommand:(NSString *)command;
- (NSDictionary *)sendCommand:(NSString *)command timeout:(NSUInteger)millis;
```

|  Param  |                                          Description                                           |       Unit      |
| ------- | ---------------------------------------------------------------------------------------------- | --------------- |
| command | Customized commands                                                                            |                 |
| millis  | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | return the original content         | (Optional) |
| ...                                       | id         |                                     | (Optional) |

**Example:**

``` objc
// none main thread (Amba)
NSDictionary<NSString *, id> *response = [_remoteCamera sendCommand:@"{\"msg_id\": 1, \"type\": \"app_status\"}"];
response:
@{
    @"errorCode": @0,
    @"rval": @0,
    @"msg_id": @1,
    @"type": @"app_status",
    @"param": @"record"
}
```

``` objc
// none main thread (Novatek)
NSDictionary<NSString *, id> *response = [_remoteCamera sendCommand:@"http://192.168.1.254/?custom=1&cmd=3012"];
response:
@{
    @"errorCode": @0,
    @"param": @"<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<NSString *>ECOSDEMO00010027</NSString *>\n</Function>"
}
```

<a name="FNRemoteCamera-getLivePath"></a>
## 2.7 - getLivePath
Get the default path of live streaming 

### Attention
- Streaming path may be different by the change of TYPE_MODE, TPYE_VIDEO_RESOLUTION and other settings parameters, it is recommended to obtain the latest stream path before playing the live video.

``` objc
// Call in none main thread
- (NSDictionary *)getLivePath;
- (NSDictionary *)getLivePath:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | path of live streaming              |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getLivePath];
response:
@{
    @"errorCode": @0,
    @"param": @"rtsp://192.168.42.1/live"
}
```

<a name="FNRemoteCamera-getLivePaths"></a>
## 2.8 - getLivePaths
Get all paths of LiveStreaming streaming, there may be multiple streams

### Attention
- Streaming path may be different by the change of TYPE_MODE, TPYE_VIDEO_RESOLUTION and other settings parameters, it is recommended to obtain the latest stream path before playing the live video.

``` objc
// Call in none main thread
- (NSDictionary *)getLivePaths;
- (NSDictionary *)getLivePaths:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                          Description                          |
| ----------------------------------------- | ---------- | ------------------------------------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                           |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSArray *  | [Streaming info list](#FNRemoteCamera-getLivePaths-LivePaths) |

<a name="FNRemoteCamera-getLivePaths-LivePaths"></a>
**Streaming info list (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|              Key (NSString *)              | Value Type |      Description      |
| ------------------------------------------ | ---------- | --------------------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey)   | NSString * | streaming path        |
| [KEY_DESCRIPTION](#FNConstants-GeneralKey) | NSString * | streaming description |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getLivePaths];
response:
@{
    @"errorCode": @0,
    @"param": 
        @[
            @{
                @"param": @"rtsp://192.168.42.1/live",
                @"description": @"main"
            },
            @{
                @"param": @"rtsp://192.168.42.1/live2",
                @"description": @"back"
            }
        ]
}
```

<a name="FNRemoteCamera-startRecord"></a>
## 2.9 - startRecord
Start to record

``` objc
// Call in none main thread
- (NSDictionary *)startRecord;
- (NSDictionary *)startRecord:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera startRecord];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-stopRecord"></a>
## 2.10 - stopRecord
Stop recording. Camera decide to return the video path or not.

``` objc
// Call in none main thread
- (NSDictionary *)stopRecord;
- (NSDictionary *)stopRecord:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | video path                          | (Optional) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera stopRecord];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-getRecordTime"></a>
## 2.11 - getRecordTime
Get the current recording time

``` objc
// Call in none main thread
- (NSDictionary *)getRecordTime;
- (NSDictionary *)getRecordTime:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Unit   |
| ----------------------------------------- | ---------- | ----------------------------------- | --------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |           |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | The current recording time          | Second(s) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getRecordTime];
response:
@{
    @"errorCode": @0,
    @"param": @"120"
}
```

<a name="FNRemoteCamera-takePhoto"></a>
## 2.12 - takePhoto
Take photos. Camera decide to return the path of photo. It calls [stopTakePhoto](#FNRemoteCamera-stopTakePhoto) to stop capturing for burst capture.

``` objc
// Call in none main thread
- (NSDictionary *)takePhoto;
- (NSDictionary *)takePhoto:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | photo path                          | (Optional) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera takePhoto];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/PIC0002.jpg"
}
```

<a name="FNRemoteCamera-stopTakePhoto"></a>
## 2.13 - stopTakePhoto
Stop capturing. Camera decide to return the path of photo.

``` objc
// Call in none main thread
- (NSDictionary *)stopTakePhoto;
- (NSDictionary *)stopTakePhoto:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | photo path                          | (Optional) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera stopTakePhoto];
response:
@{
    @"errorCode": @0,
    @"param": @"/tmp/DCIM/PIC0003.jpg"
}
```

<a name="FNRemoteCamera-getFileList"></a>
## 2.14 - getFileList
Get the file list in camera. Please switch to "playback" mode if camera support [TYPE_MODE](#FNConstants-GeneralType). Please refer to [setSetting(TYPE_MODE, @"playback")](#FNRemoteCamera-setSetting)

``` objc
// Call in none main thread
- (NSDictionary *)getFileList:(NSString *)srcPath;
- (NSDictionary *)getFileList:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                          Description                                           |       Unit      |
| ------- | ---------------------------------------------------------------------------------------------- | --------------- |
| srcPath | file path of camera, root path can be got by [connect](#FNRemoteCamera-connect)                |                 |
| millis  | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                    Description                    |
| ----------------------------------------- | ---------- | ------------------------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)               |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSArray *  | [File list](#FNRemoteCamera-getFileList-FileList) |

<a name="FNRemoteCamera-getFileList-FileList"></a>
**File list (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                  Key (NSString *)                  | Value Type |                              Description                               |         Unit        |    Note    |
| -------------------------------------------------- | ---------- | ---------------------------------------------------------------------- | ------------------- | ---------- |
| [VALUE_FILE_NAME](#FNConstants-GeneralValue)       | NSString * | File name                                                              |                     |            |
| [VALUE_FILE_PATH](#FNConstants-GeneralValue)       | NSString * | File path                                                              |                     |            |
| [VALUE_FILE_DATE](#FNConstants-GeneralValue)       | NSString * | File date                                                              | yyyy-MM-dd HH:mm:ss |            |
| [VALUE_FILE_SIZE](#FNConstants-GeneralValue)       | NSString * | File size                                                              | bytes               |            |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | Video resolution                                                       |                     | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | Video duration                                                         | Second(s)           | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | Video fps                                                              |                     | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | File permission [(Note2.14.1)](#FNRemoteCamera-getFileList-Note2.14.1) |                     | (Optional) |
| ...                                                | NSString * | Other file info                                                        |                     | (Optional) |

<a name="FNRemoteCamera-getFileList-Note2.14.1"></a>
**Note2.14.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getFileList:@"/tmp/DCIM/"];
response:
@{
    @"errorCode": @0,
    @"param": 
        @[
            @{
                @"name": @"MOV0001.mp4",
                @"path": @"/tmp/DCIM/MOV0001.mp4",
                @"date": @"2018-01-01 00:00:00",
                @"size": @"4096",
                @"resolution": @"1920x1080",
                @"duration": @"60",
                @"fps": @"30"
            },
            @{
                @"name": @"PIC0002.jpg",
                @"path": @"/tmp/DCIM/PIC0002.jpg",
                @"date": @"2018-01-02 00:00:00",
                @"size": @"512",
                @"resolution": @"4032x3024"
            },
            @{
                @"name": @"EVE0003.mp4",
                @"path": @"/tmp/DCIM/EVE0003.mp4",
                @"date": @"2018-01-03 00:00:00",
                @"size": @"2048",
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
        ]
}
```

<a name="FNRemoteCamera-sessionHolder"></a>
## 2.15 - sessionHolder
Keep the connection with camera, it is used with [NOTIFICATION_QUERY_SESSION_HOLDER](#FNConstants-NotificationID). Please refer to [onNotification](#FNListenerDelegate-onNotification)

``` objc
// Call in none main thread
- (NSDictionary *)sessionHolder;
- (NSDictionary *)sessionHolder:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera sessionHolder];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-getSettingsList"></a>
## 2.16 - getSettingsList
Get the settings list of camera. It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect).

``` objc
// Call in none main thread
- (NSDictionary *)getSettingsList;
- (NSDictionary *)getSettingsList:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| ...                                       | NSString * | current setting value               |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getSettingsList];
response:
@{
    @"errorCode": @0,
    @"video_audio": @"on",
    @"camera_free": @"1048576",
    @"format": @"on",
    @"wifi": @"TestWiFi|00000000",
    @"wifi_ssid": @"TestWiFi",
    @"wifi_password": @"00000000",
    @"mode": @"video"
}
```

<a name="FNRemoteCamera-getSetting"></a>
## 2.17 - getSetting
Get the current setting value of camera. It can be got from [getSettingsList](#FNRemoteCamera-getSettingsList). 
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.


``` objc
// Call in none main thread
- (NSDictionary *)getSetting:(NSString *)type;
- (NSDictionary *)getSetting:(NSString *)type timeout:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| type   | Camera settings                                                                                |                 |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_TYPE](#FNConstants-GeneralKey)       | NSString * | Camera settings                     |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | current setting value               |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getSetting:TYPE_VIDEO_AUDIO];
response:
@{
    @"errorCode": @0,
    @"type": @"video_audio",
    @"param": @"on"
}
```

<a name="FNRemoteCamera-getSettingOptions"></a>
## 2.18 - getSettingOptions
Get the setting options of camera. It can be got from [getSettingsList](#FNRemoteCamera-getSettingsList).  
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.

``` objc
// Call in none main thread
- (NSDictionary *)getSettingOptions:(NSString *)type;
- (NSDictionary *)getSettingOptions:(NSString *)type timeout:(NSUInteger)millis;
```

| Param  |                                          Description                                           |       Unit      |
| ------ | ---------------------------------------------------------------------------------------------- | --------------- |
| type   | Camera settings                                                                                |                 |
| millis | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|                   Key (NSString *)                  | Value Type |                                Description                                 |    Note    |
| --------------------------------------------------- | ---------- | -------------------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)           | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                                        |            |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | NSString * | Camera settings                                                            |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | NSString * | current setting value  [(Note2.18.1)](#FNRemoteCamera-connect-Note2.18.1)  |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | NSString * | Setting permission [(Note2.18.2)](#FNRemoteCamera-connect-Note2.18.2)      | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | NSString * | Length limitation [(Note2.18.3)](#FNRemoteCamera-connect-Note2.18.3)       | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | NSString * | Character limitation [(Note2.18.4)](#FNRemoteCamera-connect-Note2.18.4)    | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | BOOL       | Allow password is empty [(Note2.18.5)](#FNRemoteCamera-connect-Note2.18.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.18.1"></a>
**Note2.18.1:** &ensp;If there is more than one option, each option is separated by ";"; if there are multiple definitions, each definition is separated by "|"; if it is a date, the date format is "yyyy-MM-dd HH: mm: ss" .  
<a name="FNRemoteCamera-connect-Note2.18.2"></a>
**Note2.18.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.18.3"></a>
**Note2.18.3:** &ensp;"8-32" means that this setting only allows to input a minimum of 8 characters and a maximum of 32 characters. "1-32 | 8-32" means that this setting has two parameters with the same rule. 
<a name="FNRemoteCamera-connect-Note2.18.4"></a>
**Note2.18.4:** &ensp;"abc123" means that only allows to input "a", "b", "c", "1", "2", "3" in this setting. "abc123 | def456" means that this setting has two parameters with the same rule.  
<a name="FNRemoteCamera-connect-Note2.18.5"></a>
**Note2.18.5:** &ensp;YES means follow the rule [Note2.18.3](#FNRemoteCamera-connect-Note2.18.3) and also allows to input empty string.

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera getSettingOptions:TYPE_WIFI];
response:
@{
    @"errorCode": @0,
    @"type": @"wifi",
    @"param": @"ssid|password",
    @"permission": @"settable",
    @"limit_length": @"1-32|8-32",
    @"limit_character": @"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
    @"allow_empty_password": @(YES)
}
```

<a name="FNRemoteCamera-setSetting"></a>
## 2.19 - setSetting
Set the settings of camera. Camera settings can be got from [getSettingsList](#FNRemoteCamera-getSettingsList). Setting options can be got from [getSettingOptions](#FNRemoteCamera-getSettingOptions).  
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.

### Attention
- Some settings can not be set when camera is recording, please wait for the recording stop, otherwise there will be error [ERROR_RECORDING_OPERATION] (# FNConstants-ErrorCode).
- Some settings need to stop streaming first, so be sure to listen for [NOTIFICATION_VF_STOP] (# FNConstants-NotificationID), [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE] (# FNConstants-NotificationID) and do related processing.

``` objc
// Call in none main thread
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param timeout:(NSUInteger)millis;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param resetLive:(BOOL)resetLive;
- (NSDictionary *)setSetting:(NSString *)type param:(NSString *)param resetLive:(BOOL)resetLive timeout:(NSUInteger)millis;
```

|   Param   |                                          Description                                           |       Unit      |
| --------- | ---------------------------------------------------------------------------------------------- | --------------- |
| type      | Camera settings                                                                                |                 |
| param     | setting value                                                                                  |                 |
| resetLive | Whether to restart LiveStreaming, the default is YES                                           |                 |
| millis    | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |                          Description                           |    Note    |
| ----------------------------------------- | ---------- | -------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode)                            |            |
| [KEY_TYPE](#FNConstants-GeneralKey)       | NSString * | Camera settings                                                |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | [Special setting conditions](#FNRemoteCamera-setSetting-param) | (Optional) |

<a name="FNRemoteCamera-setSetting-param"></a>
**Special setting conditions (NSString \*)**

|                             KEY_PARAMETER                              |                            Description                             |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [PARAM_COMPLETE](#FNConstants-GeneralParameter)                        | Effective immediately                                              |
| [PARAM_RESET_IMMEDIATE](#FNConstants-GeneralParameter)                 | Take effect immediately and the camera is disconnected immediately |
| [PARAM_RESET_AFTER_DISCONNECT](#FNConstants-GeneralParameter)          | Effective after camera is disconnected                             |
| [PARAM_RESET_AFTER_CAMERA_WIFI_RESTART](#FNConstants-GeneralParameter) | Effective after Wifi is reset                                      |
| [PARAM_RESET_AFTER_CAMERA_RESTART](#FNConstants-GeneralParameter)      | Effective after Camera is reboot                                   |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera setSetting:TYPE_WIFI param:@"TestWifi01|1234567890"];
response:
@{
    @"errorCode": @0,
    @"type": @"wifi",
    @"param": @"reset_after_camera_wifi_restart"
}
```

<a name="FNRemoteCamera-deleteFile"></a>
## 2.20 - deleteFile
Delete the specified file, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList)

``` objc
// Call in none main thread
- (NSDictionary *)deleteFile:(NSString *)srcPath;
- (NSDictionary *)deleteFile:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                          Description                                           |       Unit      |
| ------- | ---------------------------------------------------------------------------------------------- | --------------- |
| srcPath | specified file path                                                                            | millisecond(ms) |
| millis  | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` objc
// none main thread
NSDictionary<NSString *, id> *response = [_remoteCamera deleteFile:@"/tmp/DCIM/MOV0001.mp4"];
response:
@{
    @"errorCode": @0
}
```

<a name="FNRemoteCamera-getStreamingPath"></a>
## 2.21 - getStreamingPath
Obtain the specified file stream path

### Attention
- Specified streaming format must be supported by camera, otherwise it is not working

``` objc
// Call in none main thread
- (NSDictionary *)getStreamingPath:(NSString *)srcPath protocol:(NSString *)protocol;
- (NSDictionary *)getStreamingPath:(NSString *)srcPath protocol:(NSString *)protocol timeout:(NSUInteger)millis;
```

|  Param   |                                          Description                                           |       Unit      |
| -------- | ---------------------------------------------------------------------------------------------- | --------------- |
| srcPath  | specified file path                                                                            |                 |
| protocol | specified streaming format, nil means don't specify                                            |                 |
| millis   | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (NSDictionary<NSString \*, id\> \*)**

|              Key (NSString *)             | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | NSNumber * | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | NSString * | File streaming path                 |

**Example:**

``` objc
// none main thread, if the camera only supports rtsp, it get the rtsp streaming path no matter protocol is set to nil or "http".
SDictionary<NSString *, id> *response = [_remoteCamera getStreamingPath:@"/tmp/DCIM/MOV0001.mp4" protocol:@"rtsp"];

response:
@{
    @"errorCode": @0,
    @"param": @"rtsp://192.168.42.1/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-downloadFile"></a>
## 2.22 - downloadFile
Download specified file, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onFileTransfer] (# OnRemoteCameraListener-onFileTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be downloaded first and then from the top to the bottom.
- Camera thumbnails and files share the same transmission list, you can not download files and thumbnails at the same time.

``` objc
// Could call in any thread 
- (void)downloadFile:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority append:(BOOL)append;
- (void)downloadFile:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority append:(BOOL)append timeout:(NSUInteger)millis;
```

|  Param   |                                          Description                                           |       Unit      |
| -------- | ---------------------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onFileTransfer](#FNListenerDelegate-onFileTransfer)                   |                 |
| destPath | target file in local                                                                           |                 |
| srcPath  | Remoted source path                                                                            |                 |
| top      | Insert from the top of the download list                                                       |                 |
| priority | Priority, the smaller number is first                                                          |                 |
| append   | Resume transmission support, it depends on camera                                              |                 |
| millis   | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example:**

``` objc
// Could call in any thread 
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0001.mp4" srcPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0002.mp4" srcPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0003.mp4" srcPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0004.mp4" srcPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1 append:YES];
[_remoteCamera downloadFile:nil destPath:@"/phone/Download/MOV0005.mp4" srcPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1 append:YES];

// MOV0001.mp4 There is only 1 task, the first downloading
// MOV0005.mp4 Priority number is the smallest, the second downloading
// MOV0004.mp4 Priority number is the smallest, the third downloading
// MOV0002.mp4 the fourth downloading
// MOV0003.mp4 the fifth downloading
```

<a name="FNRemoteCamera-stopDownloadFile"></a>
## 2.23 - stopDownloadFile
Stop download the specific file or stop all downloading. The file is obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onFileTransfer] (#FNListenerDelegate-onFileTransfer), and the details are  in [(Note4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all downoadings, please do not stop it one by one.
- Stop all downloadings do not affect thumbnails downloadings or file uploadings

``` objc
// Could call in any thread 
- (void)stopDownloadFile:(NSString *)srcPath deleteCache:(BOOL)deleteCache;
- (void)stopDownloadFile:(NSString *)srcPath deleteCache:(BOOL)deleteCache timeout:(NSUInteger)millis;
```

|    Param    |                                          Description                                           |       Unit      |
| ----------- | ---------------------------------------------------------------------------------------------- | --------------- |
| srcPath     | Remoted source path                                                                            |                 |
| deleteCache | clear all cache                                                                                |                 |
| millis      | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified file download task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopDownloadFile:@"/tmp/DCIM/MOV0001.mp4" deleteCache:NO];
```

**Example (Stop all file downloadings task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopDownloadFile:nil deleteCache:NO];
```

<a name="FNRemoteCamera-downloadThumb"></a>
## 2.24 - downloadThumb
Download specified file thumbnails, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList), and the download status is notified by [onThumbTransfer] (# FNListenerDelegate-onThumbTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be downloaded first and then from the top to the bottom.
- Camera thumbnails and files share the same transmission list, you can not download files and thumbnails at the same time.

``` objc
// Could call in any thread 
- (void)downloadThumb:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority;
- (void)downloadThumb:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath top:(BOOL)top priority:(int)priority timeout:(NSUInteger)millis;
```

|  Param   |                                          Description                                           |       Unit      |
| -------- | ---------------------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onThumbTransfer](#FNListenerDelegate-onThumbTransfer)                 |                 |
| destPath | target thumbnails in local                                                                     |                 |
| srcPath  | Remoted source path                                                                            |                 |
| top      | Insert from the top of the download list                                                       |                 |
| priority | Priority, the smaller number is first                                                          |                 |
| millis   | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example:**

``` objc
// Could call in any thread 
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0001.thumb" srcPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0002.thumb" srcPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0003.thumb" srcPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0004.thumb" srcPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1];
[_remoteCamera downloadThumb:nil destPath:@"/phone/Cache/MOV0005.thumb" srcPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1];

// MOV0001.mp4 There is only 1 task, the first downloading
// MOV0005.mp4 Priority number is the smallest, the second downloading
// MOV0004.mp4 Priority number is the smallest, the third downloading
// MOV0002.mp4 the fourth downloading
// MOV0003.mp4 the fifth downloading
```

<a name="FNRemoteCamera-stopDownloadThumb"></a>
## 2.25 - stopDownloadThumb
Stop download the specific thumbnails or stop all downloading. The file is obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onThumbTransfer](#FNListenerDelegate-onThumbTransfer), and the details are  in [(Note4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all downoadings, please do not stop it one by one.
- Stop all downloadings do not affect thumbnails downloadings or file uploadings

``` objc
// Could call in any thread 
- (void)stopDownloadThumb:(NSString *)srcPath;
- (void)stopDownloadThumb:(NSString *)srcPath timeout:(NSUInteger)millis;
```

|  Param  |                                          Description                                           |       Unit      |
| ------- | ---------------------------------------------------------------------------------------------- | --------------- |
| srcPath | Remoted source path                                                                            |                 |
| millis  | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified thumbnail downloading task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopDownloadThumb:@"/tmp/DCIM/MOV0001.mp4"];
```

**Example (Stop all thumbnails downloading task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopDownloadThumb:nil];
```

<a name="FNRemoteCamera-uploadFile"></a>
## 2.26 - uploadFile
Upload the specified file, the upload status is notified by [onFileTransfer] (# FNListenerDelegate-onFileTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be uploading first and then from the top to the bottom.
- File uploadings and file downloadings share the same transmission list, you can not uploading files and downloading files at the same time.

``` objc
// Could call in any thread 
- (void)uploadFile:(id)userInfo srcPath:(NSString *)srcPath destPath:(NSString *)destPath top:(BOOL)top priority:(int)priority;
- (void)uploadFile:(id)userInfo srcPath:(NSString *)srcPath destPath:(NSString *)destPath top:(BOOL)top priority:(int)priority timeout:(NSUInteger)millis;
```

|  Param   |                                          Description                                           |       Unit      |
| -------- | ---------------------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onFileTransfer](#FNListenerDelegate-onFileTransfer)                   |                 |
| srcPath  | target file in local                                                                           |                 |
| destPath | Remoted source path                                                                            |                 |
| top      | Insert from the top of the download list                                                       |                 |
| priority | Priority, the smaller number is first                                                          |                 |
| millis   | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example:**

``` objc
// Could call in any thread 
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0001.mp4" destPath:@"/tmp/DCIM/MOV0001.mp4" top:NO priority:1];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0002.mp4" destPath:@"/tmp/DCIM/MOV0002.mp4" top:NO priority:0];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0003.mp4" destPath:@"/tmp/DCIM/MOV0003.mp4" top:NO priority:0];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0004.mp4" destPath:@"/tmp/DCIM/MOV0004.mp4" top:NO priority:-1];
[_remoteCamera uploadFile:nil srcPath:@"/phone/Download/MOV0005.mp4" destPath:@"/tmp/DCIM/MOV0005.mp4" top:YES priority:-1];

// MOV0001.mp4 There is only 1 task, the first uploading
// MOV0005.mp4 Priority number is the smallest, the second uploading
// MOV0004.mp4 Priority number is the smallest, the third uploading
// MOV0002.mp4 the fourth uploading
// MOV0003.mp4 the fifth uploading
```

<a name="FNRemoteCamera-stopUploadFile"></a>
## 2.27 - stopUploadFile
Stop upload the specific file or stop all uploadings. The upload status is notified by [onFileTransfer] (# FNListenerDelegate-onFileTransfer) and details [(Note 4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all uploadings, please do not stop it one by one.
- Stop all uploadings do not affect thumbnails downloadings or file uploadings

``` objc
// Could call in any thread 
- (void)stopUploadFile:(NSString *)destPath;
- (void)stopUploadFile:(NSString *)destPath timeout:(NSUInteger)millis;
```

|  Param   |                                          Description                                           |       Unit      |
| -------- | ---------------------------------------------------------------------------------------------- | --------------- |
| destPath | Local source path                                                                              |                 |
| millis   | set timeout value，default is [REMOTECAMERA_DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified file uploading task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopUploadFile:@"/phone/Download/MOV0001.mp4"];
```

**Example (Stop all file uploading task)：**

``` objc
// Could call in any thread 
[_remoteCamera stopUploadFile:nil];
```

<a name="FNRemoteCamera-actionComplete"></a>
## 2.28 - actionComplete
Complete a notification action similar to [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE] (# FNConstants-NotificationID), refer to [onNotification] (# FNListenerDelegate-onNotification)

``` objc
// Could call in any thread 
- (void)actionComplete:(FNNotification)notificationId;
```

|     Param      |   Description   |
| -------------- | --------------- |
| notificationId | Notification ID |

**Example:**

``` objc
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    if (notificationId == NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE) {
        // Waiting for the player to stop
        [_remoteCamera actionComplete:notificationId];
    }
}
```

<a name="FNRemoteCamera-typeOut"></a>
## 2.29 - typeOut
Acquire the string by the SDK conversion. It will return directly if do not need convert.

``` objc
// Could call in any thread 
- (NSString *)typeOut:(NSString *)type;
```

| Param |   Description   |
| ----- | --------------- |
| type  | Camera settings |

**return (NSString \*)**

| typeOut (NSString *) |       Description        |
| -------------------- | ------------------------ |
| ...                  | Converted setting string |

**Example:**

``` objc
// Could call in any thread 
NSString *typeOut = [_remoteCamera typeOut:@"app_status"];
typeOut: @"status"
```

<a name="FNRemoteCamera-paramOut"></a>
## 2.30 - paramOut
Acquire the string by the SDK conversion. It will return directly if do not need convert.

### Attention
- type must be a string converted via SDK, please refer to [typeOut] (# FNRemoteCamera-typeOut)

``` objc
// Could call in any thread 
- (NSString *)paramOut:(NSString *)type param:(NSString *)param;
```

| Param |       Description        |
| ----- | ------------------------ |
| type  | Camera settings          |
| param | Camera setting parameter |

**return (NSString \*)**

| paramOut (NSString *) |       Description        |
| --------------------- | ------------------------ |
| ...                   | Converted setting string |

**Example:**

``` objc
// Could call in any thread 
NSString *typeOut = [_remoteCamera typeOut:@"video_cyclic"];
typeOut: @"video_cyclic"
NSString *paramOut = [_remoteCamera paramOut:typeOut param:@"3minutes"];
paramOut: @"3 min"
```

<a name="FNListenerDelegate"></a>
## 3. Camera control monitor - FNListenerDelegate

<a name="FNListenerDelegate-onNotification"></a>
## 3.1 - onNotification
Monitor various camera notifications, including undefined notifications

``` objc
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo;
```

|     Param      |                               Description                               |    Note    |
| -------------- | ----------------------------------------------------------------------- | ---------- |
| notificationId | [NotificationID](#FNConstants-NotificationID)                           |            |
| otherInfo      | [Other custom parameters](#FNListenerDelegate-onNotification-OtherInfo) | (Optional) |

<a name="FNListenerDelegate-onNotification-OtherInfo"></a>
**Other custom parameters (<HashMap<NSString \*, id\>)**

|               Key (String)               | Value Type |                        Description                        |    Note    |
| ---------------------------------------- | ---------- | --------------------------------------------------------- | ---------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey) | id         | Notification information or original notification content | (Optional) |
| ...                                      | id         | Other notification information                            | (Optional) |

**Example:**

``` objc
// Ambarella
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    switch (notificationId) {
        case NOTIFICATION_UNDEFINED: {
            otherInfo:
            @{
                @"msg_id": @7,
                @"type": @"custom_notify",
                @"param": @"/tmp/DCIM/MOV0001.mp4"
            }
        }
        case NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // Waiting for the player to stop
            [_remoteCamera actionComplete:notificationId];
        }
        case NOTIFICATION_STARTING_VIDEO_RECORD: {
            // notification of start video recording
        }
    }
}
```

``` objc
// Novatek
- (void)onNotification:(FNNotification)notificationId otherInfo:(NSDictionary *)otherInfo {
    switch (notificationId) {
        case NOTIFICATION_UNDEFINED: {
            otherInfo:
            @{
                @"param": @"<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<NSString *>ECOSDEMO00010027</NSString *>\n</Function>"
            }
        }
        case NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // Waiting for the player to stop
            [_remoteCamera actionComplete:notificationId];
        }
        case NOTIFICATION_STARTING_VIDEO_RECORD: {
            // notification of start video recording
        }
    }
}
```

<a name="FNListenerDelegate-onFileTransfer"></a>
## 3.2 - onFileTransfer
Notifications of File downloading and uploading status 

``` objc
- (void)onFileTransfer:(id)userInfo
              destPath:(NSString *)destPath
               srcPath:(NSString *)srcPath
               sizeNow:(long long)sizeNow
               sizeAll:(long long)sizeAll
              fileInfo:(NSDictionary *)fileInfo
                status:(FNDataTransferStatus)status;
```

|  Param   |                                            Description                                             |    Note    |
| -------- | -------------------------------------------------------------------------------------------------- | ---------- |
| userInfo | userInfo by [downloadFile](#FNRemoteCamera-downloadFile)、[uploadFile](#FNRemoteCamera-uploadFile) |            |
| destPath | target file in local                                                                               |            |
| srcPath  | Remoted source path                                                                                |            |
| sizeNow  | Transferred size                                                                                   |            |
| sizeAll  | Total transfer siz, -1 means unknown size                                                          |            |
| fileInfo | [Other file parameters](#FNListenerDelegate-onFileTransfer-FileInfo)                               | (Optional) |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                                      |            |

<a name="FNListenerDelegate-onFileTransfer-FileInfo"></a>
**Other file parameters (<NSDictionary<NSString \*, NSString \*\> \*)**

|                  Key (NSString *)                  | Value Type |                                 Description                                 |    Unit   |    Note    |
| -------------------------------------------------- | ---------- | --------------------------------------------------------------------------- | --------- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | Video resolution                                                            |           | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | Video duration                                                              | Second(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | Video fps                                                                   |           | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | File permission [(Note3.2.1)](#FNListenerDelegate-onFileTransfer-Note3.2.1) |           | (Optional) |
| ...                                                | NSString * | Other file info                                                             |           | (Optional) |

<a name="FNListenerDelegate-onFileTransfer-Note3.2.1"></a>
**Note3.2.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` objc
- (void)onFileTransfer:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath sizeNow:(long long)sizeNow sizeAll:(long long)sizeAll fileInfo:(NSDictionary *)fileInfo status:(FNDataTransferStatus)status {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            @{
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
        }
        case DOWNLOADING: {
            // File is downloading
            NSInteger progress = (NSInteger) (sizeNow * 100 / sizeAll);
        }
        case DOWNLOAD_STOP: {
            // Download file is stopped
        }
        case DOWNLOAD_FAIL: {
            // Download file is fail
        }
    }
}
```

<a name="FNListenerDelegate-onThumbTransfer"></a>
## 3.3 - onThumbTransfer
Notifications of thumbnails downloading

``` objc
- (void)onThumbTransfer:(id)userInfo
               destPath:(NSString *)destPath
                srcPath:(NSString *)srcPath
                sizeNow:(long long)sizeNow
                sizeAll:(long long)sizeAll
               fileInfo:(NSDictionary *)fileInfo
                  isIdr:(BOOL)isIdr
                 status:(FNDataTransferStatus)status;
```

|  Param   |                                 Description                                  |    Note    |
| -------- | ---------------------------------------------------------------------------- | ---------- |
| userInfo | userInfo set by [downloadThumb](#FNRemoteCamera-downloadThumb)               |            |
| destPath | target file in local                                                         |            |
| srcPath  | Remoted source path                                                          |            |
| sizeNow  | Transferred size                                                             |            |
| sizeAll  | Total transfer siz, -1 means unknown size                                    |            |
| fileInfo | [Other file parameters](#FNListenerDelegate-onThumbTransfer-FileInfo)        | (Optional) |
| isIdr    | 是否為idr frame [(Note3.3.1)](#FNListenerDelegate-onThumbTransfer-Note3.3.1) |            |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                |            |

<a name="FNListenerDelegate-onThumbTransfer-Note3.3.1"></a>
**Note3.3.1:** &ensp;It needs to be convert if it is idr frame.

<a name="FNListenerDelegate-onThumbTransfer-FileInfo"></a>
**Other file parameters (<NSDictionary<NSString \*, NSString \*\> \*)**

|                  Key (NSString *)                  | Value Type |                                 Description                                  |    Unit   |    Note    |
| -------------------------------------------------- | ---------- | ---------------------------------------------------------------------------- | --------- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | NSString * | Video resolution                                                             |           | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | NSString * | Video duration                                                               | Second(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | NSString * | Video fps                                                                    |           | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | NSString * | File permission [(Note3.3.2)](#FNListenerDelegate-onThumbTransfer-Note3.3.2) |           | (Optional) |
| ...                                                | NSString * | Other file info                                                              |           | (Optional) |

<a name="FNListenerDelegate-onThumbTransfer-Note3.3.2"></a>
**Note3.3.2:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` objc
- (void)onThumbTransfer:(id)userInfo destPath:(NSString *)destPath srcPath:(NSString *)srcPath sizeNow:(long long)sizeNow sizeAll:(long long)sizeAll fileInfo:(NSDictionary *)fileInfo isIdr:(BOOL)isIdr status:(FNDataTransferStatus)status {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            @{
                @"resolution": @"1920x1080",
                @"duration": @"30",
                @"fps": @"30",
                @"permission": @"readonly"
            }
            if (isIdr) {
                // need to be converted
            }
        }
        case DOWNLOAD_FAIL: {
            // Download file is fail
        }
    }
}
```

<a name="FNListenerDelegate-onCameraUnstableAndReconnectSuccess"></a>
## 3.4 - onCameraUnstableAndReconnectSuccess
Connection is instable, SDK auto reconnects/disconnects successfully

### Attention
- All transmissions will be stopped because there are a complete disconnection and the connection.

``` objc
- (void)onCameraUnstableAndReconnectSuccess;
```

**Example:**

``` objc
- (void)onCameraUnstableAndReconnectSuccess {
    // Camera connection is unstable, refresh UI All transfers have stopped after reconnecting successfully
}
```

<a name="FNListenerDelegate-onDisconnected"></a>
## 3.5 - onDisconnected
The connection is not stable, the SDK has been disconnected

### Attention
- Because the SDK has been disconnected, you must reconnect it, please refer to [connect] (# FNRemoteCamera-connect)

``` objc
- (void)onDisconnected;
```

**Example:**

``` objc
- (void)onDisconnected {
    // Camera connection is unstable, refresh UI All transfers have stopped
}
```

<a name="FNDataTransferStatus"></a>
## 4. Transfer status - FNDataTransferStatus
Status of file and thumbnails transferring

``` objc
typedef enum {
    DOWNLOADING = 0,
    DOWNLOADED = 1,
    DOWNLOAD_STOP = 2,
    DOWNLOAD_CANNOT_STOP = 3,
    DOWNLOAD_FILE_CREATE_FAIL = 4,
    DOWNLOAD_SOURCE_NOT_FOUND = 5,
    DOWNLOAD_NOT_SUPPORT = 6,
    DOWNLOAD_FAIL = 7,
    UPLOADING = 8,
    UPLOADED = 9,
    UPLOAD_STOP = 10,
    UPLOAD_CANNOT_STOP = 11,
    UPLOAD_SOURCE_NOT_FOUND = 12,
    UPLOAD_NOT_SUPPORT = 13,
    UPLOAD_FAIL = 14,
} FNDataTransferStatus;
```

|    FNDataTransferStatus   |                            Description                            |
| ------------------------- | ----------------------------------------------------------------- |
| DOWNLOADING               | Downloading                                                       |
| DOWNLOADED                | Downloading is complete                                           |
| DOWNLOAD_STOP             | Downloading is stopped [(Note4.1)](#FNDataTransferStatus-Note4.1) |
| DOWNLOAD_CANNOT_STOP      | Stop downloading is not support                                   |
| DOWNLOAD_FILE_CREATE_FAIL | Local file creation is failed                                     |
| DOWNLOAD_SOURCE_NOT_FOUND | Remote source is lost                                             |
| DOWNLOAD_NOT_SUPPORT      | Downloading is not support                                        |
| DOWNLOAD_FAIL             | Downloading fail by other reasons                                 |
| UPLOADING                 | Uploading                                                         |
| UPLOADED                  | Uploading is complete                                             |
| UPLOAD_STOP               | Uploading is stopped [(Note4.1)](#FNDataTransferStatus-Note4.1)   |
| UPLOAD_CANNOT_STOP        | Stop uploading is not support                                     |
| UPLOAD_SOURCE_NOT_FOUND   | Local file is lost                                                |
| UPLOAD_NOT_SUPPORT        | Uploading is not support                                          |
| UPLOAD_FAIL               | Uploading fail by other reasons                                   |

<a name="FNDataTransferStatus-Note4.1"></a>
**Note4.1:** &ensp;Only task in the transmission was stopped will be notified, tasks that has not been transmitted in the transmission list will be clear.

<a name="FNRemoteDiscovery"></a>
## 5. Looking for equipment - FNRemoteDiscovery
FNRemoteDiscovery could scan all devices. They have to be connected successfully by [FNRemoteCamera](#FNRemoteCamera) to make sure they are cameras. Default is scanned by wifi connection.

<a name="FNRemoteDiscovery-GeneralConstants"></a>
### General parameters

``` objc
typedef NS_OPTIONS(NSUInteger, FNDiscoveryProtocol) {
    FNDiscoveryProtocolNone = 0,
    FNDiscoveryProtocolWifi = 1 << 0,
    FNDiscoveryProtocolP2p = 1 << 1,
    FNDiscoveryProtocolBle = 1 << 2
};

#define DISCOVERY_KEY_IP            @"IP"
#define DISCOVERY_KEY_MAC           @"MAC"
#define DISCOVERY_KEY_SSID          @"SSID"
#define DISCOVERY_KEY_TYPE          @"TYPE"
#define DISCOVERY_KEY_MSG           @"MSG"
#define DISCOVERY_KEY_NAME          @"NAME"
#define DISCOVERY_KEY_UID           @"UID"
#define DISCOVERY_KEY_PROTOCOL      @"PROTOCOL"

#define DISCOVERY_TYPE_UNKNOWN      @"UNKNOWN"
#define DISCOVERY_TYPE_AMBA         @"AMBA"
#define DISCOVERY_TYPE_NOVATEK      @"NOVATEK"
#define DISCOVERY_TYPE_OTUS         @"OTUS"
#define DISCOVERY_TYPE_AIT          @"AIT"
#define DISCOVERY_TYPE_ICATCH       @"ICATCH"

#define DISCOVERY_PROTOCOL_WIFI     @"WIFI"
#define DISCOVERY_PROTOCOL_P2P      @"P2P"
#define DISCOVERY_PROTOCOL_BLE      @"BLE"

#define DEFAULT_MIN_SCAN_PERIOD     1000  // 1 sec
```

<a name="FNRemoteDiscovery-shareInstance"></a>
## 5.1 - shareInstance
Get the instance object of FNRemoteDiscovery 

``` objc
// Could call in any thread 
+ (instancetype)shareInstance;
```

**Example:**

``` objc
// Could call in any thread 
FNRemoteDiscovery *_remoteDiscovery = [FNRemoteDiscovery shareInstance];
```

<a name="FNRemoteDiscovery-setDiscoveryProtocol"></a>
## 5.2 - setDiscoveryProtocol
Set discovery protocol

### Attention
- Must be used before [registerListener] (# FNRemoteDiscovery-registerListener), or after [[UnregisterListener] (# FNRemoteDiscovery-unregisterListener)) and [OnRemoteDiscoveryListener] (#FNRemoteDiscoveryListener)

``` objc
// Could call in any thread 
- (void)setDiscoveryProtocol:(FNDiscoveryProtocol)discoveryProtocol;
```

|       Param       |                                                                              Description                                                                               |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| discoveryProtocol | set discovery protocol, default is [FNDiscoveryProtocolWifi](#FNRemoteDiscovery-GeneralConstants) &#124; [FNDiscoveryProtocolP2p](#FNRemoteDiscovery-GeneralConstants) |

**Example:**

``` objc
// Could call in any thread 
[_remoteDiscovery setDiscoveryProtocol:FNDiscoveryProtocolWifi | FNDiscoveryProtocolP2p];
```

<a name="FNRemoteDiscovery-setScanPeriod"></a>
## 5.3 - setScanPeriod
Set the scan interval

### Attention
- The minimum of scan interval is [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants)

``` objc
// Could call in any thread 
- (void)setScanPeriod:(NSUInteger)scanPeriod;
```

|   Param    |                                             Description                                              |       Unit      |
| ---------- | ---------------------------------------------------------------------------------------------------- | --------------- |
| scanPeriod | Set the scan interval, the minimum is [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants) | millisecond(ms) |

**Example:**

``` objc
// Could call in any thread 
[_remoteDiscovery setScanPeriod:1000];
```

<a name="FNRemoteDiscovery-scanAllDevice"></a>
## 5.4 - scanAllDevice
Scan the all devices

### Attention
- Other devices except the current connected wifi device may not be scanned if scanning interval is too short, it is not recommended to set scan interval less than 1 second or instead of long scan [registerListener] (# FNRemoteDiscovery-registerListener).
- This API takes lots of time and do not call in main thread

``` objc
// Call in none main thread
- (NSArray *)scanAllDevice:(NSUInteger)scanTimeout;
```

|    Param    |      Description       |       Unit      |
| ----------- | ---------------------- | --------------- |
| scanTimeout | Specify this scan time | millisecond(ms) |

**return (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                        Key (NSString *)                       | Value Type |                                 Description                                  |    Note    |
| ------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------- | ---------- |
| [DISCOVERY_KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | NSString * | Device IP                                                                    |            |
| [DISCOVERY_KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device MAC                                                                   |            |
| [DISCOVERY_KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device WiFi SSID                                                             | (Optional) |
| [DISCOVERY_KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device manufactory [(Note5.4.1)](#FNRemoteDiscovery-scanAllDevice-Note5.4.1) | (Optional) |
| [DISCOVERY_KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device information                                                           | (Optional) |
| [DISCOVERY_KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device name, BLE name                                                        | (Optional) |
| [DISCOVERY_KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device UID                                                                   | (Optional) |
| [DISCOVERY_KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | NSString * | Discovery protocol [(Note5.4.2)](#FNRemoteDiscovery-scanAllDevice-Note5.4.2) |            |

<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.1"></a>
**Note5.4.1:** &ensp;[DISCOVERY_TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.2"></a>
**Note5.4.2:** &ensp;[DISCOVERY_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**Example:**

``` objc
// none main thread
NSArray<NSDictionary<NSString *, NSString *> *> *deviceList = [_remoteDiscovery scanAllDevice:1000];
deviceList:
@[
    @{
        @"IP": @"192.168.0.1",
        @"MAC": @"AA:BB:CC:DD:EE:FF",
        @"SSID": @"TestWiFi",
        @"TYPE": @"UNKNOWN",
        @"PROTOCOL": @"WIFI"
    },
    @{
        @"IP": @"192.168.0.101",
        @"MAC": @"GG:HH:II:JJ:KK:LL",
        @"MSG": @"SDV360_T3",
        @"TYPE": @"OTUS",
        @"UID": @"zxcvbnmasdfghjkl",
        @"PROTOCOL": @"P2P"
    },
    @{
        @"IP": @"ble:MM:NN:OO:PP:QQ:RR",
        @"MAC": @"MM:NN:OO:PP:QQ:RR",
        @"NAME": @"BLECamera",
        @"TYPE": @"AMBA",
        @"PROTOCOL": @"BLE"
    }
]
```

<a name="FNRemoteDiscovery-registerListener"></a>
## 5.5 - registerListener
Register [OnRemoteDiscoveryListener] (# OnRemoteDiscoveryListener) for a long time to monitor, support multiple registration, unregister it while it is not in use, please refer to [unregisterListener] (# FNRemoteDiscovery-unregisterListener)

``` objc
// Could call in any thread 
- (void)registerListener:(id<FNRemoteDiscoveryListener>)listener;
```

|  Param   |                              Description                              |
| -------- | --------------------------------------------------------------------- |
| listener | Instantiation [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) |

**Example:**

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList {

}

// Could call in any thread 
[_remoteDiscovery registerListener:self];
```

<a name="FNRemoteDiscovery-unregisterListener"></a>
## 5.6 - unregisterListener
Unregister [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener)

``` objc
// Could call in any thread 
- (void)unregisterListener:(id<FNRemoteDiscoveryListener>)listener;
```

|  Param   |                              Description                              |
| -------- | --------------------------------------------------------------------- |
| listener | Instantiation [FNRemoteDiscoveryListener](#FNRemoteDiscoveryListener) |

**Example:**

``` objc
// Could call in any thread 
[_remoteDiscovery unregisterListener:self];
```

<a name="FNRemoteDiscovery-startOtusP2pServer"></a>
## 5.7 - startOtusP2pServer
Enable the Otus P2P server function

``` objc
// Could call in any thread 
- (void)startOtusP2pServer:(NSString *)domainName listener:(id<FNOtusP2pListener>)listener;
```

|   Param    |                      Description                      |
| ---------- | ----------------------------------------------------- |
| domainName | Otus Domain                                           |
| listener   | Instantiation [FNOtusP2pListener](#FNOtusP2pListener) |

**Example:**

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error {

}

NSString *domainName = @"domain_name";
// Could call in any thread 
[_remoteDiscovery startOtusP2pServer:domainName listener:self];
```

<a name="FNRemoteDiscovery-stopOtusP2pServer"></a>
## 5.8 - stopOtusP2pServer
Disable the Otus P2P server function

### Attention
- All devices are using p2p connection will be disconnected by closing the P2P server.

``` objc
// Could call in any thread 
- (void)stopOtusP2pServer;
```

**Example:**

``` objc
// Could call in any thread 
[_remoteDiscovery stopOtusP2pServer];
```

<a name="FNRemoteDiscovery-setOtusP2pUids"></a>
## 5.9 - setOtusP2pUids
Set the Otus P2P Pairing List to let P2P Server establish a P2P channel

### Attention
- Set the pairing list again. The new paired object[FNOtusP2pInfo] (# FNOtusP2pInfo) in new list will be paired and the missing one will be disconnected.

``` objc
// Could call in any thread 
- (void)setOtusP2pUids:(NSArray<FNOtusP2pInfo *> *)infos;
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| infos | [FNOtusP2pInfo](#FNOtusP2pInfo) Paired objects list |

**Example:**

``` objc
FNOtusP2pInfo *info1 = [[FNOtusP2pInfo alloc] initWithUid:@"zxcvbnmasdfghjkl" mac:@"AA:BB:CC:DD:EE:FF" password:@"12345678"];
FNOtusP2pInfo *info2 = [[FNOtusP2pInfo alloc] initWithUid:@"qwertyuiopasdfgh" mac:@"GG:HH:II:JJ:KK:LL"];
// Could call in any thread 
[_remoteDiscovery setOtusP2pUids:@[info1, info2]];
```

<a name="FNRemoteDiscoveryListener"></a>
## 6. Scan devices listener - FNRemoteDiscoveryListener
OnRemoteDiscoveryListener will return all devices.

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList"></a>
## 6.1 - didUpdateDeviceList

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList;
```

|   Param    |                               Description                                |
| ---------- | ------------------------------------------------------------------------ |
| deviceList | [Device list](#FNRemoteDiscoveryListener-didUpdateDeviceList-DeviceList) |
|            |                                                                          |

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-DeviceList"></a>
**Device list (NSArray<NSDictionary<NSString \*, NSString \*\> \*\> \*)**

|                        Key (NSString *)                       | Value Type |                                        Description                                         |    Note    |
| ------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------ | ---------- |
| [DISCOVERY_KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | NSString * | Device IP                                                                                  |            |
| [DISCOVERY_KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device MAC                                                                                 |            |
| [DISCOVERY_KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device WiFi SSID                                                                           | (Optional) |
| [DISCOVERY_KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device manufactory [(Note6.1.1)](#FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.1) | (Optional) |
| [DISCOVERY_KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device information                                                                         | (Optional) |
| [DISCOVERY_KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | NSString * | Device name, BLE name                                                                      | (Optional) |
| [DISCOVERY_KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | NSString * | Device UID                                                                                 | (Optional) |
| [DISCOVERY_KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | NSString * | Scan protocol [(Note6.1.2)](#FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.2)      |            |

<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.1"></a>
**Note6.1.1:** &ensp;[DISCOVERY_TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscoveryListener-didUpdateDeviceList-Note6.1.2"></a>
**Note6.1.2:** &ensp;[DISCOVERY_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[DISCOVERY_PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**Example:**

``` objc
- (void)didUpdateDeviceList:(NSArray *)deviceList {
    deviceList:
    @[
        @{
            @"IP": @"192.168.0.1",
            @"MAC": @"AA:BB:CC:DD:EE:FF",
            @"SSID": @"TestWiFi",
            @"TYPE": @"UNKNOWN",
            @"PROTOCOL": @"WIFI"
        },
        @{
            @"IP": @"192.168.0.101",
            @"MAC": @"GG:HH:II:JJ:KK:LL",
            @"MSG": @"SDV360_T3",
            @"TYPE": @"OTUS",
            @"UID": @"zxcvbnmasdfghjkl",
            @"PROTOCOL": @"P2P"
        },
        @{
            @"IP": @"ble:MM:NN:OO:PP:QQ:RR",
            @"MAC": @"MM:NN:OO:PP:QQ:RR",
            @"NAME": @"BLECamera",
            @"TYPE": @"AMBA",
            @"PROTOCOL": @"BLE"
        }
    ]
}
```

<a name="FNOtusP2pListener"></a>
## 7. Otus P2P server listener - FNOtusP2pListener
FNOtusP2pListener will return all pairing object and pairing error information of Otus P2P.

<a name="FNOtusP2pListener-didOtusP2pInfoError"></a>
## 7.1 - didOtusP2pInfoError

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error;
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| info  | [Otus P2P pairing object](#FNOtusP2pInfo)           |
| error | [Otus P2P ErrorCode](#FNConstants-OtusP2PErrorCode) |

**Example:**

``` objc
- (void)didOtusP2pInfoError:(FNOtusP2pInfo *)info error:(unsigned int)error {
    info: [@"mac": @"AA:BB:CC:DD:EE:FF", @"uid": @"zxcvbnmasdfghjkl", @"password": @"12345678"]
    switch (error) {
        case OTUS_P2P_AUTH_ERROR: {
            // Password of Otus P2P pairing object is wrong
        }
    }
}
```

<a name="FNOtusP2pInfo"></a>
## 8. Otus P2P pairing object - FNOtusP2pInfo
Otus P2P pairing object is set to [setOtusP2pUids](#FNRemoteDiscovery-setOtusP2pUids) and Otus P2P server try to establish a P2P channel

``` objc
// Could call in any thread 
- (instancetype)initWithUid:(NSString *)uid mac:(NSString *)mac;
- (instancetype)initWithUid:(NSString *)uid mac:(NSString *)mac password:(NSString *)password;
```

|  Param   |              Description               |
| -------- | -------------------------------------- |
| uid      | P2P pairing MAC                        |
| mac      | P2P pairing UID                        |
| password | P2P pairing password，default is empty |

**Example:**

``` objc
// Could call in any thread 
FNOtusP2pInfo *info1 = [[FNOtusP2pInfo alloc] initWithUid:@"qwertyuiopasdfgh" mac:@"GG:HH:II:JJ:KK:LL"];
FNOtusP2pInfo *info2 = [[FNOtusP2pInfo alloc] initWithUid:@"zxcvbnmasdfghjkl" mac:@"AA:BB:CC:DD:EE:FF" password:@"12345678"];
```

<a name="FNConstants"></a>
## 9. General parameters - FNConstants

<a name="FNConstants-ErrorCode"></a>
## 9.1 ErrorCode

``` objc
typedef enum {
    ERROR_OK = 0,
    ERROR_UNDEFINED = -1,
    ERROR_NOT_SUPPORT = -2,
    ERROR_INVALID_TOKEN = -3,
    ERROR_COMMAND_TIMEOUT = -4,
    ERROR_SEND_COMMAND_ERROR = -5,
    ERROR_RECEIVED_COMMAND_ERROR = -6,
    ERROR_SESSION_START_FAIL = -7,
    ERROR_REACH_MAX_CLIENT = -8,
    ERROR_NO_MORE_SPACE = -9,
    ERROR_FILE_READ_ONLY = -10,
    ERROR_FILE_ERROR = -11,
    ERROR_INVALID_PATH = -12,
    ERROR_SYSTEM_BUSY = -13,
    ERROR_CARD_ERROR = -14,
    ERROR_CARD_REMOVED = -15,
    ERROR_FW_ERROR = -16,
    ERROR_HDMI_INSERTED = -17,
    ERROR_CONFIG_FILE_NOT_EXIST = -18,
    ERROR_DIR_EXIST = -19,
    ERROR_FOLDER_FULL = -20,
    ERROR_PERMISSION_DENIED = -21,
    ERROR_AUTHENTICATION_FAILED = -22,
    ERROR_DELETE_FAILED = -23,
    ERROR_BATTERY_LOW = -24,
    ERROR_PIV_NOT_ALLOWED = -25,
    ERROR_FORCE_STOP = -26,
    ERROR_READY_FOR_REBOOT = -27,
    ERROR_FILE_DOWNLOADING = -28,
    ERROR_MODE_ERROR = -29,
    ERROR_RECORDING_OPERATION = -30,
    ERROR_WIFI_DISABLED = -31,
    ERROR_MAY_SYSTEM_PERMISSION_ERROR = -100,
} FNErrorCode;
```

<a name="FNConstants-NotificationID"></a>
## 9.2 Notification ID

``` objc
typedef enum {
    NOTIFICATION_UNDEFINED = 0,
    NOTIFICATION_NEW_MW_STATE_PREVIEW = 1,
    NOTIFICATION_SESSION_DISCON_MANUAL_OP = 2,
    NOTIFICATION_RES_HDMI_INSERT = 3,
    NOTIFICATION_STORAGE_RUNOUT = 4,
    NOTIFICATION_STORAGE_IO_ERROR = 5,
    NOTIFICATION_MEMORY_RUNOUT = 6,
    NOTIFICATION_REACH_INDEX_LIMIT = 7,
    NOTIFICATION_REACH_FILE_LIMIT = 8,
    NOTIFICATION_CARD_REMOVED = 9,
    NOTIFICATION_CANNOT_ISSUE_PIV = 10,
    NOTIFICATION_BOSS_BOOT_READY = 11,
    NOTIFICATION_BOSS_NET_RECONNECTED = 12,
    NOTIFICATION_FW_UPGRADE_COMPLETE = 13,
    NOTIFICATION_GET_FILE_COMPLETE = 14,
    NOTIFICATION_PUT_FILE_COMPLETE = 15,
    NOTIFICATION_PUT_FILE_FAIL = 16,
    NOTIFICATION_DISCONNECT_HDMI = 17,
    NOTIFICATION_DISCONNECT_SHUTDOWN = 18,
    NOTIFICATION_STARTING_VIDEO_RECORD = 19,
    NOTIFICATION_VIDEO_RECORD_COMPLETE = 20,
    NOTIFICATION_PHOTO_TAKEN = 21,
    NOTIFICATION_CONTINUE_CAPTURE_START = 22,
    NOTIFICATION_CONTINUE_CAPTURE_STOP = 23,
    NOTIFICATION_CONTINUE_BURST_START = 24,
    NOTIFICATION_CONTINUE_BURST_COMPLETE = 25,
    NOTIFICATION_LOW_BATTERY_WARNING = 26,
    NOTIFICATION_LOW_STORAGE_WARNING = 27,
    NOTIFICATION_TIMELAPSE_VIDEO_STATUS = 28,
    NOTIFICATION_TIMELAPSE_PHOTO_STATUS = 29,
    NOTIFICATION_CAMERA_CONNECT_TO_PC = 30,
    NOTIFICATION_LOG_UPDATED = 31,
    NOTIFICATION_POWER_MODE_CHANGE = 32,
    NOTIFICATION_VF_START = 33,
    NOTIFICATION_VF_STOP = 34,
    NOTIFICATION_AUTO_FILE_DELETE = 35,
    NOTIFICATION_LOW_SPEED_CARD = 36,
    NOTIFICATION_QUERY_SESSION_HOLDER = 37,
    NOTIFICATION_MIC_ON = 38,
    NOTIFICATION_MIC_OFF = 39,
    NOTIFICATION_POWER_OFF = 40,
    NOTIFICATION_REMOVE_BY_USER = 41,
    NOTIFICATION_FILE_PROTECT_OFF = 42,
    NOTIFICATION_FILE_PROTECT_ON = 43,
    NOTIFICATION_AUTO_FILE_CYCLIC = 44,
    NOTIFICATION_CHANGE_PHOTO_MODE = 45,
    NOTIFICATION_CHANGE_VIDEO_MODE = 46,
    NOTIFICATION_CHANGE_PLAYBACK_MODE = 47,
    NOTIFICATION_CHANGE_PARKING_MONITOR_ON = 48,
    NOTIFICATION_CHANGE_PARKING_MONITOR_OFF = 49,
    NOTIFICATION_HEARTBEAT = 50,
    NOTIFICATION_DISCONNECT = 51,
    NOTIFICATION_LIVEVIEW_RESET = 52,
    NOTIFICATION_CARD_INSERTED = 53,
    NOTIFICATION_CARD_ERROR = 54,
    NOTIFICATION_BATTERY_LEVEL_CHANGED = 55,
    NOTIFICATION_PHOTO_SELFTIMER_COUNT = 56,
    NOTIFICATION_CAR_GO_FORWARD = 57,
    NOTIFICATION_CAR_GO_BACKWARD = 58,
    NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE = 59,
    NOTIFICATION_RECORD_FAIL = 60,
    NOTIFICATION_CHECK_AUTO_RECORD = 61,
    NOTIFICATION_REMIND_TO_STOP_DOWNLOAD_IN_LIVE_STREAMING = 62,
    NOTIFICATION_EVENT_FOLDER_FULL = 63,
} FNNotification;
```

<a name="FNConstants-GeneralKey"></a>
## 9.3 General Key

``` objc
#define KEY_ERROR_CODE                                  @"errorCode"
#define KEY_TYPE                                        @"type"
#define KEY_PARAMETER                                   @"param"
#define KEY_PERMISSION                                  @"permission"
#define KEY_SETTINGINFOS                                @"settinginfos"
#define KEY_OPTIONS                                     @"options"
#define KEY_COUNT                                       @"count"
#define KEY_DESCRIPTION                                 @"description"
#define KEY_RTSP_TRANSPORT                              @"rtsp_transport"
#define KEY_LIMIT_LENGTH                                @"limit_length"
#define KEY_LIMIT_CHARACTER                             @"limit_character"
#define KEY_ALLOW_EMPTY_PASSWORD                        @"allow_empty_password"
```

<a name="FNConstants-GeneralValue"></a>
## 9.4 General Value

``` objc
#define VALUE_PERMISSION_READONLY                       @"readonly"
#define VALUE_PERMISSION_SETTABLE                       @"settable"
#define VALUE_PERMISSION_MULTIPLE_SETTABLE              @"multiple_settable"
#define VALUE_PERMISSION_WRITEONLY                      @"setonly"
#define VALUE_FILE_NAME                                 @"name"
#define VALUE_FILE_PATH                                 @"path"
#define VALUE_FILE_DATE                                 @"date"
#define VALUE_FILE_SIZE                                 @"size"
#define VALUE_FILE_RESOLUTION                           @"resolution"
#define VALUE_FILE_DURATION                             @"duration"
#define VALUE_FILE_FPS                                  @"fps"
#define VALUE_FILE_PERMISSION                           @"permission"
#define VALUE_RTMP_TYPE_OFF                             @"off"
#define VALUE_RTMP_TYPE_YOUTUBE                         @"youtube"
#define VALUE_RTMP_TYPE_EASYLIVE                        @"easylive"
#define VALUE_RTMP_TYPE_FACEBOOK                        @"facebook"
#define VALUE_RTMP_STATUS_DISCONNECT                    @"disconnect"
#define VALUE_RTMP_STATUS_CONNECTING                    @"connecting"
#define VALUE_RTMP_STATUS_CONNECTED                     @"connected"
#define VALUE_RTMP_STATUS_RECONNECTING                  @"reconnecting"
#define VALUE_RTMP_STATUS_STREAMING_FAIL                @"streaming_fail"
#define VALUE_P2P_TYPE_OFF                              @"off"
#define VALUE_P2P_TYPE_OTUS                             @"otus"
#define VALUE_P2P_STATUS_DISCONNECT                     @"disconnect"
#define VALUE_P2P_STATUS_CONNECTING                     @"connecting"
#define VALUE_P2P_STATUS_CONNECTED                      @"connected"
#define VALUE_P2P_STATUS_RECONNECTING                   @"reconnecting"
#define VALUE_P2P_STATUS_CONNECT_FAIL                   @"connect_fail"
#define VALUE_PUSH_NOTIFICATION_TYPE_IOS_PRODUCT        @"ios_product"
#define VALUE_PUSH_NOTIFICATION_TYPE_IOS_DEVELOPMENT    @"ios_development"
#define VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_GOOGLE     @"android_google"
#define VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_BAIDU      @"android_baidu"
```

<a name="FNConstants-GeneralParameter"></a>
## 9.5 General Parameter

``` objc
#define PARAM_COMPLETE                          @"complete"
#define PARAM_RESET_IMMEDIATE                   @"reset_immediate"
#define PARAM_RESET_AFTER_DISCONNECT            @"reset_after_disconnect"
#define PARAM_RESET_AFTER_CAMERA_WIFI_RESTART   @"reset_after_camera_wifi_restart"
#define PARAM_RESET_AFTER_CAMERA_RESTART        @"reset_after_camera_restart"
```

<a name="FNConstants-GeneralType"></a>
## 9.6 General Type

``` objc
// Video Settings
#define TYPE_VIDEO_RESOLUTION           @"video_resolution"
#define TYPE_VIDEO_QUALITY              @"video_quality"
#define TYPE_VIDEO_TIMELAPSE            @"video_timelapse"
#define TYPE_VIDEO_TIMELAPSE_DURATION   @"video_timelapse_duration"
#define TYPE_VIDEO_SLOWMOTION           @"video_slowmotion"
#define TYPE_VIDEO_STAMP                @"video_stamp"
#define TYPE_VIDEO_STAMP_DATE           @"video_stamp_date"
#define TYPE_VIDEO_STAMP_TIME           @"video_stamp_time"
#define TYPE_VIDEO_STAMP_DRIVERID       @"video_stamp_driverid"
#define TYPE_VIDEO_HDR                  @"video_hdr"
#define TYPE_VIDEO_AUDIO                @"video_audio"
#define TYPE_VIDEO_MOTION_DET           @"video_motion_det"
#define TYPE_AUTO_RECORD                @"auto_record"
#define TYPE_VIDEO_CYCLIC               @"video_cyclic"
#define TYPE_LIVE_RESOLUTION            @"live_resolution"
#define TYPE_VIDEO_BITRATE              @"video_bitrate"
#define TYPE_LIVE_BITRATE               @"live_bitrate"
#define TYPE_PIP_STYLE                  @"pip_style"
#define TYPE_VIDEO_FISHEYE_MODE         @"video_fisheye_mode"
#define TYPE_VIDEO_WDR                  @"video_wdr"

// Photo Settings
#define TYPE_PHOTO_RESOLUTION           @"photo_resolution"
#define TYPE_PHOTO_QUALITY              @"photo_quality"
#define TYPE_PHOTO_TIMELAPSE            @"photo_timelapse"
#define TYPE_PHOTO_STAMP                @"photo_stamp"
#define TYPE_PHOTO_STAMP_DATE           @"photo_stamp_date"
#define TYPE_PHOTO_STAMP_TIME           @"photo_stamp_time"
#define TYPE_PHOTO_STAMP_DRIVERID       @"photo_stamp_driverid"
#define TYPE_CAPTURE_MODE               @"capture_mode"
#define TYPE_CONTINUE_SHOT              @"continue_shot"
#define TYPE_PHOTO_BURST                @"photo_burst"
#define TYPE_PHOTO_SELFTIMER            @"photo_selftimer"
#define TYPE_PHOTO_FISHEYE_MODE         @"photo_fisheye_mode"
#define TYPE_PHOTO_WDR                  @"photo_wdr"
#define TYPE_PHOTO_EV                   @"photo_ev"

// GPS Settings
#define TYPE_GPS                        @"gps"
#define TYPE_GPS_VOICE                  @"gps_voice"
#define TYPE_FCWS                       @"fcws"
#define TYPE_LDWS                       @"ldws"

// Other Settings
#define TYPE_MODE                       @"mode"
#define TYPE_FISHEYE_MODE               @"fisheye_mode"
#define TYPE_STAMP                      @"stamp"
#define TYPE_EV                         @"ev"
#define TYPE_DUAL_STREAMS               @"dual_streams"
#define TYPE_CAMERA_CLOCK               @"camera_clock"
#define TYPE_CAMERA_DATE                @"camera_date"
#define TYPE_CAMERA_TIME                @"camera_time"
#define TYPE_WIFI                       @"wifi"
#define TYPE_WIFI_SSID                  @"wifi_ssid"
#define TYPE_WIFI_PASSWORD              @"wifi_password"
#define TYPE_WIFI_ENABLE                @"wifi_enable"
#define TYPE_DRIVERID                   @"driverid"
#define TYPE_AUTO_POWEROFF              @"auto_poweroff"
#define TYPE_SENSOR_SENSITIVITY         @"sensor_sensitivity"
#define TYPE_TV_MODE                    @"tv_mode"
#define TYPE_FORMAT                     @"format"
#define TYPE_LANGUAGE                   @"language"
#define TYPE_CAMERA_RESET               @"camera_reset"
#define TYPE_WIFI_RECONNECT             @"wifi_reconnect"
#define TYPE_VIDEO_STREAM_TYPE          @"video_stream_type"
#define TYPE_STREAM_TYPE                @"stream_type"
#define TYPE_FILE_PROTECT               @"file_protect"
#define TYPE_WIFI_STATION               @"wifi_station"
#define TYPE_WIFI_STATION_SSID          @"wifi_station_ssid"
#define TYPE_WIFI_STATION_PASSWORD      @"wifi_station_password"
#define TYPE_WIFI_STATION_TIMEOUT       @"wifi_station_timeout"
#define TYPE_WIFI_MODE                  @"wifi_mode"
#define TYPE_ZOOM_MAX                   @"zoom_max"
#define TYPE_ZOOM_CURRENT               @"zoom_current"
#define TYPE_SENSOR_ROTATE              @"sensor_rotate"
#define TYPE_BACK_SENSOR_ROTATE         @"back_sensor_rotate"
#define TYPE_SHARPNESS                  @"sharpness"
#define TYPE_COLOR                      @"color"
#define TYPE_ISO                        @"iso"
#define TYPE_WB                         @"wb"
#define TYPE_VOLUME                     @"volume"
#define TYPE_PARKING_MONITOR            @"parking_monitor"
#define TYPE_BUTTON_SOUND               @"button_sound"
#define TYPE_RECORDING_SETTING          @"recording_setting"
#define TYPE_HTTP_DOWNLOAD_PORT         @"http_download_port"
#define TYPE_HTTP_PLAYBACK_PORT         @"http_playback_port"
#define TYPE_VIDEO_DELAY_POWER_OFF      @"video_delay_power_off"
#define TYPE_VIDEO_EV                   @"video_ev"
#define TYPE_AUTO_SCREEN_POWEROFF       @"auto_screen_poweroff"
#define TYPE_UPDATE_FIRMWARE            @"update_firmware"
#define TYPE_LIGHT_FREQUENCY            @"light_frequency"
#define TYPE_RTMP_STREAM_ID             @"rtmp_stream_id"
#define TYPE_RTMP_STREAM_ID_YOUTUBE     @"rtmp_stream_id_youtube"
#define TYPE_RTMP_STREAM_ID_FACEBOOK    @"rtmp_stream_id_facebook"
#define TYPE_RTMP_STREAM_ID_EASYLIVE    @"rtmp_stream_id_easylive"
#define TYPE_RTMP_ENABLE                @"rtmp_enable"
#define TYPE_RTMP_STATUS                @"rtmp_status"
#define TYPE_STREAM_CHANNEL             @"stream_channel"
#define TYPE_GPS_TIMEZONE               @"gps_timezone"
#define TYPE_SPEED_WARNING              @"speed_warning"
#define TYPE_PIP_ENABLE                 @"pip_enable"
#define TYPE_BACK_EV                    @"back_ev"
#define TYPE_STAMP_ISO                  @"stamp_iso"
#define TYPE_BONJOUR_DISCOVERY_NAME     @"bonjour_discovery_name"
#define TYPE_POWER_VOICE                @"power_voice"
#define TYPE_SOS                        @"sos"
#define TYPE_CHECK_AUTO_RECORD          @"check_auto_record"
#define TYPE_STAMP_GPS                  @"stamp_gps"
#define TYPE_P2P_ENABLE                 @"p2p_enable"
#define TYPE_P2P_UID                    @"p2p_uid"
#define TYPE_P2P_STATUS                 @"p2p_status"
#define TYPE_P2P_PASSWORD               @"p2p_password"
#define TYPE_STITCHIMG_MODE             @"stitching_mode"
#define TYPE_RTSP_TRANSPORT             @"rtsp_transport"
#define TYPE_P2P_DOMAIN_OTUS            @"p2p_domain_otus"
#define TYPE_SCREEN_BRIGHTNESS          @"screen_brightness"
#define TYPE_PUSH_NOTIFICATION          @"push_notification"
#define TYPE_DEVICE_LOCATION            @"device_location"

// Settings Info
#define TYPE_STATUS                 @"status"
#define TYPE_CARD_STATUS            @"card_status"
#define TYPE_VIDEO_FREE             @"video_free"
#define TYPE_PHOTO_FREE             @"photo_free"
#define TYPE_CAMERA_FREE            @"camera_free"
#define TYPE_CAMERA_TOTAL           @"camera_total"
#define TYPE_BATTERY_LEVEL          @"battery_level"
```

<a name="FNConstants-OtusP2PErrorCode"></a>
## 9.7 Otus P2P ErrorCode

``` objc
#define OTUS_P2P_NOT_INITIALIZED                0x80000000
#define OTUS_P2P_EXCEED_MAX_SERVICE             0x80000001
#define OTUS_P2P_BIND_LOCAL_SERVICE             0x80000002
#define OTUS_P2P_LISTEN_LOCAL_SERVICE           0x80000003
#define OTUS_P2P_FAIL_CREATE_THREAD             0x80000004
#define OTUS_P2P_ALREADY_CONNECTED              0x80000005
#define OTUS_P2P_DISCONNECTED                   0x80000006
#define OTUS_P2P_ALREADY_INITIALIZED            0x80000007
#define OTUS_P2P_INVALID_SID                    0x80000008
#define OTUS_P2P_UID_UNLICENSE                  0x80000009
#define OTUS_P2P_BIND_UID_NO_PERMISSION         0x80000010
#define OTUS_P2P_UID_NOT_SUPPORT_RELAY          0x80000011
#define OTUS_P2P_UID_NOT_SUPPORT_P2P            0x80000012
#define OTUS_P2P_DEVICE_NOT_ONLINE              0x80000013
#define OTUS_P2P_DEVICE_NOT_LISTENING           0x80000014
#define OTUS_P2P_NETWORK_UNREACHABLE            0x80000015
#define OTUS_P2P_FAILED_SETUP_CONNECTION        0x80000016
#define OTUS_P2P_LOGIN_FAILED                   0x80000017
#define OTUS_P2P_EXCEED_MAX_SESSION             0x80000018
#define OTUS_P2P_CLIENT_NOT_SUPPORT             0x80000019
#define OTUS_P2P_INVALID_ARG                    0x80000020
#define OTUS_P2P_SYSTEM_RESOURCE_LACK           0x80000021
#define OTUS_P2P_FAIL_RESOLVE_HOSTNAME          0x80000022
#define OTUS_P2P_FAIL_CREATE_MUTEX              0x80000023
#define OTUS_P2P_SETCALLBACK_NULL               0x80000024
#define OTUS_P2P_FAIL_GET_DNSIP                 0x80000025
#define OTUS_P2P_FAIL_STOP_THREAD               0x80000026
#define OTUS_P2P_SERVICE_PROTOCOL_NOT_SUPPORT   0x80000027
#define OTUS_P2P_INVALID_PORTMAPPING_INDEX      0x80000028
#define OTUS_P2P_SDK_INCOMPATIBLE               0x80000029
#define OTUS_P2P_INVALID_OPTNAME                0x8000002a
#define OTUS_P2P_INVALID_OPT                    0x8000002b
#define OTUS_P2P_EXPIRED                        0x8000002c
#define OTUS_P2P_ENCRYPT_FAILED                 0x8000002d
#define OTUS_P2P_DECRYPT_FAILED                 0x8000002e
#define OTUS_P2P_NEED_AUTH                      0x10000007
#define OTUS_P2P_AUTH_ERROR                     0x10000008
```
