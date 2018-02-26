# Android SDK Introduction

<a name="Environment"></a>
## 1. SDK Preparation

<a name="Environment-API_KEY"></a>
## 1.1 - Set up the API_KEY
Please add the API_KEY in AndroidManifest.xml, the API_KEY is mappinng to specific packageName

| meta-data |        Description         |
| --------- | -------------------------- |
| name      | com.fusionnext.sdk.API_KEY |
| value     | 32 bytes                   |

**Example:**

``` xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.fusionnext.fncamera">

    <application
        android:name=".MyApplication"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name">

        <activity
            android:name=".MainActivity"
            android:label="@string/app_name">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <meta-data
            android:name="com.fusionnext.sdk.API_KEY"
            android:value="abcdefghijklmnopqrstuvwxyzabcdef" />
    </application>
</manifest>
```

<a name="Environment-init"></a>
## 1.2 - SDK Initialization
Please set the Application ```android:name=``` in AndroidManifest.xml and initialize SDK in Application. Please refer to the example [Set up the API_KEY](#Environment-API_KEY)

``` java
public static void init(Application application);
```

|    Param    |                          Description                           |
| ----------- | -------------------------------------------------------------- |
| application | set the Application ```android:name=``` in AndroidManifest.xml |

**Example:**

``` java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        FNRemoteCamera.init(this);
    }
}
```

<a name="FNRemoteCamera"></a>
## 2. Camera Control - FNRemoteCamera
FNRemoteCamera handle the control of camera connection, disconnection, settings and etc. One FNRemoteCamera object could control a camera separately
<a name="FNRemoteCamera-GeneralConstants"></a>
### General parameters

``` java
public static final int DEFAULT_TIMEOUT = -1;
```

### Constraint
- Don't call return API in main thread

**Please don't**

``` java
// Main thread
HashMap<String, Object> response = mRemoteCamera.startRecord();
```

**Instead of**

``` java
new Thread(new Runnable() {
    @Override
    public void run() {
        // none main thread
        HashMap<String, Object> response = mRemoteCamera.startRecord();
    }
}).start();
```

<a name="FNRemoteCamera-setCustomTimeout"></a>
## 2.1 - setCustomTimeout
Set default timeout values to all APIs 

``` java
// Could call in any thread 
public void setCustomTimeout(int customTimeout);
```

|     Param     |   Description   |       Unit      |
| ------------- | --------------- | --------------- |
| customTimeout | default timeout | millisecond(ms) |

<a name="FNRemoteCamera-setRemoteCameraListener"></a>
## 2.2 - setRemoteCameraListener
Monitor the camera notification and the status return

``` java
// Could call in any thread 
public void setRemoteCameraListener(OnRemoteCameraListener listener);
```

|  Param   |                           Description                           |
| -------- | --------------------------------------------------------------- |
| listener | Instantiation [OnRemoteCameraListener](#OnRemoteCameraListener) |

**Example:**

``` java
OnRemoteCameraListener mRemoteCameraListener = new OnRemoteCameraListener() {
    // ...
});
// Could call in any thread 
mRemoteCamera.setRemoteCameraListener(mRemoteCameraListener);
```

<a name="FNRemoteCamera-isCommandReady"></a>
## 2.3 - isCommandReady
Check whether the command has been returned and could allow to send the next command
``` java
// Could call in any thread 
public boolean isCommandReady();
```

<a name="FNRemoteCamera-connect"></a>
## 2.4 - connect
Connect to the camera and get the basic information of the camera, disconnect with the camera when camera is not in use.  Please refer to [disconnect](#FNRemoteCamera-disconnect)
``` java
// Call in none main thread
public HashMap<String, Object> connect(String ip, boolean isLiveMode);
public HashMap<String, Object> connect(String ip, boolean isLiveMode, int timeout);
public HashMap<String, Object> connect(String ip, byte[] secret, boolean isLiveMode);
public HashMap<String, Object> connect(String ip, byte[] secret, boolean isLiveMode, int timeout);
```

|   Param    |                                    Description                                    |       Unit      |
| ---------- | --------------------------------------------------------------------------------- | --------------- |
| ip         | Camera ip                                                                         |                 |
| secret     | Encrypt the connection information, default is null                               |                 |
| isLiveMode | Whether to enable the LiveStreaming, the default is true                          |                 |
| timeout    | set timeout value，default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**return (HashMap<String, Object\>)**

|                 Key (String)                | Value Type |                          Description                          |    Note    |
| ------------------------------------------- | ---------- | ------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)   | int        | [ErrorCode](#FNConstants-ErrorCode)                           |            |
| platform                                    | String     | Camera platform                                               |            |
| chip                                        | String     | Chip                                                          |            |
| api_ver                                     | String     | API version                                                   |            |
| fw_ver                                      | String     | FW version                                                    |            |
| model                                       | String     | Model                                                         |            |
| brand                                       | String     | Brand                                                         |            |
| root_path                                   | String     | Root path                                                     | (Optional) |
| sdk_ver                                     | String     | FNCamera SDK version                                          |            |
| ...                                         | Object     | Other information                                             | (Optional) |
| [KEY_SETTINGINFOS](#FNConstants-GeneralKey) | ArrayList  | [Default settings menu](#FNRemoteCamera-connect-SettingInfos) |            |

<a name="FNRemoteCamera-connect-SettingInfos"></a>
**Default settings menu (ArrayList<HashMap<String, Object\>\>)**

|                     Key (String)                    | Value Type |                               Description                                |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------------ | ---------- |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | String     | Setting name                                                             |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | String     | Current setting value                                                    |            |
| [KEY_OPTIONS](#FNConstants-GeneralKey)              | String     | Setting options [(Note2.4.1)](#FNRemoteCamera-connect-Note2.4.1)         |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | String     | Setting permission [(Note2.4.2)](#FNRemoteCamera-connect-Note2.4.2)      | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | String     | Length limitation [(Note2.4.3)](#FNRemoteCamera-connect-Note2.4.3)       | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | String     | Character limitation [(Note2.4.4)](#FNRemoteCamera-connect-Note2.4.4)    | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | Boolean    | allow password is empty [(Note2.4.5)](#FNRemoteCamera-connect-Note2.4.5) | (Optional) |

<a name="FNRemoteCamera-connect-Note2.4.1"></a>
**Note2.4.1:** &ensp; If there is more than one option, each option is separated by ";"; if there are multiple definitions, each definition is separated by "|"; if it is a date, the date format is "yyyy-MM-dd HH: mm: ss" . 
<a name="FNRemoteCamera-connect-Note2.4.2"></a>
**Note2.4.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.4.3"></a>
**Note2.4.3:** &ensp;"8-32" means that this setting only allows to input a minimum of 8 characters and a maximum of 32 characters. "1-32 | 8-32" means that this setting has two parameters with the same rule.
<a name="FNRemoteCamera-connect-Note2.4.4"></a>
**Note2.4.4:** &ensp;"abc123" means that only allows to input "a", "b", "c", "1", "2", "3" in this setting. "abc123 | def456" means that this setting has two parameters with the same rule. 
<a name="FNRemoteCamera-connect-Note2.4.5"></a>
**Note2.4.5:** &ensp;true means follow the rule [Note2.4.3](#FNRemoteCamera-connect-Note2.4.3) and also allows to input empty string.

**Example:**

``` java
// Any thread
FNRemoteCamera mRemoteCamera = new FNRemoteCamera();
// None main thread
HashMap<String, Object> response = mRemoteCamera.connect("192.168.42.1", true);
response:
{
    "errorCode": 0,
    "platform": "ambarella",
    "chip": "A12",
    "api_ver": "3.0.0",
    "fw_ver": "20180101",
    "model": "ambarella",
    "brand": "ambarella",
    "root_path": "/tmp/DCIM/",
    "sdk_ver": "v1.0.100",
    "settinginfos":
        [
            {
                "type": "video_audio",
                "param": "on",
                "options": "off;on;",
                "permission": "settable"
            },
            {
                "type": "camera_free",
                "param": "1048576",
                "options": "",
                "permission": "readonly"
            },
            {
                "type": "format",
                "param": "",
                "options": "",
                "permission": "setonly"
            },
            {
                "type": "wifi",
                "param": "TestWiFi|00000000",
                "options": "ssid|password",
                "permission": "settable",
                "limit_length": "1-32|8-32",
                "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
                "allow_empty_password": true
            },
            {
                "type": "wifi_ssid",
                "param": "TestWiFi",
                "options": "",
                "permission": "settable",
                "limit_length": "1-32",
                "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
            },
            {
                "type": "wifi_password",
                "param": "00000000",
                "options": "",
                "permission": "settable",
                "limit_length": "8-32",
                "limit_character": "1234567890",
                "allow_empty_password": true
            },
            {
                "type": "camera_clock",
                "param": "2018-01-01 00:00:00",
                "options": "yyyy-MM-dd HH:mm:ss",
                "permission": "settable"
            }
        ]
}
```

<a name="FNRemoteCamera-disconnect"></a>
## 2.5 - disconnect
Disconnected with camera

``` java
// None main thread
public HashMap<String, Object> disconnect();
public HashMap<String, Object> disconnect(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value，default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.disconnect();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-sendCommand"></a>
## 2.6 - sendCommand
Send customized commands. The SDK will return the original content if the command is sent successfully, 
``` java
// None main thread
public HashMap<String, Object> sendCommand(String command);
public HashMap<String, Object> sendCommand(String command, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| command | Customized commands                                                               |                 |
| timeout | set timeout value, Default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | return the original content         | (Optional) |
| ...                                       | Object     |                                     | (Optional) |

**Example:**

``` java
// None main thread (Amba)
HashMap<String, Object> response = mRemoteCamera.sendCommand("{\"msg_id\": 1, \"type\": \"app_status\"}");
response:
{
    "errorCode": 0,
    "rval": 0,
    "msg_id": 1,
    "type": "app_status",
    "param": "record"
}
```

``` java
// None main thread (Novatek)
HashMap<String, Object> response = mRemoteCamera.sendCommand("http://192.168.1.254/?custom=1&cmd=3012");
response:
{
    "errorCode": 0,
    "param": "<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<String>ECOSDEMO00010027</String>\n</Function>"
}
```

<a name="FNRemoteCamera-getLivePath"></a>
## 2.7 - getLivePath
Get the default path of live streaming 

### Attention
- Streaming path may be different by the change of TYPE_MODE, TPYE_VIDEO_RESOLUTION and other settings parameters, it is recommended to obtain the latest stream path before playing the live video.
``` java
// None main thread
public HashMap<String, Object> getLivePath();
public HashMap<String, Object> getLivePath(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value，default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | path of live streaming              |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getLivePath();
response:
{
    "errorCode": 0,
    "param": "rtsp://192.168.42.1/live"
}
```

<a name="FNRemoteCamera-getLivePaths"></a>
## 2.8 - getLivePaths
Get all paths of LiveStreaming streaming, there may be multiple streams
### Attention
- Streaming path may be different by the change of TYPE_MODE, TPYE_VIDEO_RESOLUTION and other settings parameters, it is recommended to obtain the latest stream path before playing the live video.
``` java
// None main thread
public HashMap<String, Object> getLivePaths();
public HashMap<String, Object> getLivePaths(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |                          Description                          |
| ----------------------------------------- | ---------- | ------------------------------------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)                           |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | ArrayList  | [Streaming info list](#FNRemoteCamera-getLivePaths-LivePaths) |

<a name="FNRemoteCamera-getLivePaths-LivePaths"></a>
**Streaming info list (ArrayList<HashMap<String, String\>\>)**

|                Key (String)                | Value Type |      Description      |
| ------------------------------------------ | ---------- | --------------------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey)   | String     | streaming path        |
| [KEY_DESCRIPTION](#FNConstants-GeneralKey) | String     | streaming description |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getLivePaths();
response:
{
    "errorCode": 0,
    "param": 
        [
            {
                "param": "rtsp://192.168.42.1/live",
                "description": "main"
            },
            {
                "param": "rtsp://192.168.42.1/live2",
                "description": "back"
            }
        ]
}
```

<a name="FNRemoteCamera-startRecord"></a>
## 2.9 - startRecord
Start to record

``` java
// None main thread
public HashMap<String, Object> startRecord();
public HashMap<String, Object> startRecord(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.startRecord();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-stopRecord"></a>
## 2.10 - stopRecord
Stop recording. Camera decide to return the video path or not.

``` java
// None main thread
public HashMap<String, Object> stopRecord();
public HashMap<String, Object> stopRecord(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | video path                          | (Optional) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.stopRecord();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-getRecordTime"></a>
## 2.11 - getRecordTime
Get the current recording time

``` java
// None main thread
public HashMap<String, Object> getRecordTime();
public HashMap<String, Object> getRecordTime(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Unit   |
| ----------------------------------------- | ---------- | ----------------------------------- | --------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |           |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | The current recording time          | second(s) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getRecordTime();
response:
{
    "errorCode": 0,
    "param": "120"
}
```

<a name="FNRemoteCamera-takePhoto"></a>
## 2.12 - takePhoto
Take photos. Camera decide to return the path of photo. It calls [stopTakePhoto](#FNRemoteCamera-stopTakePhoto) to stop capturing for burst capture.
``` java
// None main thread
public HashMap<String, Object> takePhoto();
public HashMap<String, Object> takePhoto(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | photo path                          | (Optional) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.takePhoto();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/PIC0002.jpg"
}
```

<a name="FNRemoteCamera-stopTakePhoto"></a>
## 2.13 - stopTakePhoto
Stop capturing. Camera decide to return the path of photo.

``` java
// None main thread
public HashMap<String, Object> takePhoto();
public HashMap<String, Object> takePhoto(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |    Note    |
| ----------------------------------------- | ---------- | ----------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | photo path                          | (Optional) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.stopTakePhoto();
response:
{
    "errorCode": 0,
    "param": "/tmp/DCIM/PIC0003.jpg"
}
```

<a name="FNRemoteCamera-getFileList"></a>
## 2.14 - getFileList
Get the file list in camera. Please switch to "playback" mode if camera support [TYPE_MODE](#FNConstants-GeneralType). Please refer to [setSetting(FNConstants.TYPE_MODE, "playback")](#FNRemoteCamera-setSetting)
``` java
// None main thread
public HashMap<String, Object> getFileList(String srcPath);
public HashMap<String, Object> getFileList(String srcPath, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| srcPath | file path of camera, root path can be got by [connect](#FNRemoteCamera-connect)   |                 |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |                    Description                    |
| ----------------------------------------- | ---------- | ------------------------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)               |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | ArrayList  | [File list](#FNRemoteCamera-getFileList-FileList) |

<a name="FNRemoteCamera-getFileList-FileList"></a>
**File list (ArrayList<HashMap<String, String\>\>)**

|                    Key (String)                    | Value Type |                              Description                               |         Unit        |    Note    |
| -------------------------------------------------- | ---------- | ---------------------------------------------------------------------- | ------------------- | ---------- |
| [VALUE_FILE_NAME](#FNConstants-GeneralValue)       | String     | File name                                                              |                     |            |
| [VALUE_FILE_PATH](#FNConstants-GeneralValue)       | String     | File path                                                              |                     |            |
| [VALUE_FILE_DATE](#FNConstants-GeneralValue)       | String     | File date                                                              | yyyy-MM-dd HH:mm:ss |            |
| [VALUE_FILE_SIZE](#FNConstants-GeneralValue)       | String     | File size                                                              | bytes               |            |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | Video resolution                                                       |                     | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | Video duration                                                         | second(s)           | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | Video fps                                                              |                     | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | File permission [(Note2.14.1)](#FNRemoteCamera-getFileList-Note2.14.1) |                     | (Optional) |
| ...                                                | String     | Other file info                                                        |                     | (Optional) |

<a name="FNRemoteCamera-getFileList-Note2.14.1"></a>
**Note.14.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getFileList("/tmp/DCIM/");
response:
{
    "errorCode": 0,
    "param": 
        [
            {
                "name": "MOV0001.mp4",
                "path": "/tmp/DCIM/MOV0001.mp4",
                "date": "2018-01-01 00:00:00",
                "size": "4096",
                "resolution": "1920x1080",
                "duration": "60",
                "fps": "30"
            },
            {
                "name": "PIC0002.jpg",
                "path": "/tmp/DCIM/PIC0002.jpg",
                "date": "2018-01-02 00:00:00",
                "size": "512",
                "resolution": "4032x3024"
            },
            {
                "name": "EVE0003.mp4",
                "path": "/tmp/DCIM/EVE0003.mp4",
                "date": "2018-01-03 00:00:00",
                "size": "2048",
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
            }
        ]
}
```

<a name="FNRemoteCamera-sessionHolder"></a>
## 2.15 - sessionHolder
Keep the connection with camera, it is used with [NOTIFICATION_QUERY_SESSION_HOLDER](#FNConstants-NotificationID). Please refer to [onNotification](#OnRemoteCameraListener-onNotification)

``` java
// None main thread
public HashMap<String, Object> sessionHolder();
public HashMap<String, Object> sessionHolder(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.sessionHolder();
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-getSettingsList"></a>
## 2.16 - getSettingsList
Get the settings list of camera. It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect).
``` java
// None main thread
public HashMap<String, Object> getSettingsList();
public HashMap<String, Object> getSettingsList(int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| ...                                       | String     | current setting value               |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getSettingsList();
response:
{
    "errorCode": 0,
    "video_audio": "on",
    "camera_free": "1048576",
    "format": "on",
    "wifi": "TestWiFi|00000000",
    "wifi_ssid": "TestWiFi",
    "wifi_password": "00000000",
    "mode": "video"
}
```

<a name="FNRemoteCamera-getSetting"></a>
## 2.17 - getSetting
Get the current setting value of camera. It can be got from [getSettingsList](#FNRemoteCamera-getSettingsList). 
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.

``` java
// None main thread
public HashMap<String, Object> getSetting(String type);
public HashMap<String, Object> getSetting(String type, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| type    | Camera settings                                                                   |                 |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_TYPE](#FNConstants-GeneralKey)       | String     | Camera settings                     |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | Current setting value               |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getSetting(FNConstants.TYPE_VIDEO_AUDIO);
response:
{
    "errorCode": 0,
    "type": "video_audio",
    "param": "on"
}
```

<a name="FNRemoteCamera-getSettingOptions"></a>
## 2.18 - getSettingOptions
Get the setting options of camera. It can be got from [getSettingsList](#FNRemoteCamera-getSettingsList).  
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.

``` java
// None main thread
public HashMap<String, Object> getSettingOptions(String type);
public HashMap<String, Object> getSettingOptions(String type, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| type    | Camera settings                                                                   |                 |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                     Key (String)                    | Value Type |                                  Description                                  |    Note    |
| --------------------------------------------------- | ---------- | ----------------------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey)           | int        | [ErrorCode](#FNConstants-ErrorCode)                                           |            |
| [KEY_TYPE](#FNConstants-GeneralKey)                 | String     | Camera settings                                                               |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)            | String     | Current setting parameters [(Note2.18.1)](#FNRemoteCamera-connect-Note2.18.1) |            |
| [KEY_PERMISSION](#FNConstants-GeneralKey)           | String     | Setting permission [(Note2.18.2)](#FNRemoteCamera-connect-Note2.18.2)         | (Optional) |
| [KEY_LIMIT_LENGTH](#FNConstants-GeneralKey)         | String     | Length limitation [(Note2.18.3)](#FNRemoteCamera-connect-Note2.18.3)          | (Optional) |
| [KEY_LIMIT_CHARACTER](#FNConstants-GeneralKey)      | String     | Character limitation [(Note2.18.4)](#FNRemoteCamera-connect-Note2.18.4)       | (Optional) |
| [KEY_ALLOW_EMPTY_PASSWORD](#FNConstants-GeneralKey) | Boolean    | allow password is empty [(Note2.18.5)](#FNRemoteCamera-connect-Note2.18.5)    | (Optional) |

<a name="FNRemoteCamera-connect-Note2.18.1"></a>
**Note2.18.1:** &ensp;If there is more than one option, each option is separated by ";"; if there are multiple definitions, each definition is separated by "|"; if it is a date, the date format is "yyyy-MM-dd HH: mm: ss" . 
<a name="FNRemoteCamera-connect-Note2.18.2"></a>
**Note2.18.2:** &ensp;[VALUE_PERMISSION_SETTABLE](#FNConstants-GeneralValue)、[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_WRITEONLY](#FNConstants-GeneralValue)、[VALUE_PERMISSION_MULTIPLE_SETTABLE](#FNConstants-GeneralValue)  
<a name="FNRemoteCamera-connect-Note2.18.3"></a>
**Note2.18.3:** &ensp;"8-32" means that this setting only allows to input a minimum of 8 characters and a maximum of 32 characters. "1-32 | 8-32" means that this setting has two parameters with the same rule.
<a name="FNRemoteCamera-connect-Note2.18.4"></a>
**Note2.18.4:** &ensp;"abc123" means that only allows to input "a", "b", "c", "1", "2", "3" in this setting. "abc123 | def456" means that this setting has two parameters with the same rule. 
<a name="FNRemoteCamera-connect-Note2.18.5"></a>
**Note2.18.5:** &ensp;true means follow the rule [Note2.4.3](#FNRemoteCamera-connect-Note2.4.3) and also allows to input empty string.


**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.getSettingOptions(FNConstants.TYPE_WIFI);
response:
{
    "errorCode": 0,
    "type": "wifi",
    "param": "ssid|password",
    "permission": "settable",
    "limit_length": "1-32|8-32",
    "limit_character": "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ|1234567890",
    "allow_empty_password": true
}
```

<a name="FNRemoteCamera-setSetting"></a>
## 2.19 - setSetting
Set the settings of camera. Camera settings can be got from [getSettingsList](#FNRemoteCamera-getSettingsList). Setting options can be got from [getSettingOptions](#FNRemoteCamera-getSettingOptions).  
It can be got from [Default settings menu](#FNRemoteCamera-connect-SettingInfos) after camera is connected [connect](#FNRemoteCamera-connect) as well.

### Attention
- Some settings can not be set when camera is recording, please wait for the recording stop, otherwise there will be error [ERROR_RECORDING_OPERATION] (# FNConstants-ErrorCode).
- Some settings need to stop streaming first, so be sure to listen for [NOTIFICATION_VF_STOP] (# FNConstants-NotificationID), [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE] (# FNConstants-NotificationID) and do related processing.
``` java
// None main thread
public HashMap<String, Object> setSetting(String type, String param);
public HashMap<String, Object> setSetting(String type, String param, int timeout);
public HashMap<String, Object> setSetting(String type, String param, boolean resetLive);
public HashMap<String, Object> setSetting(String type, String param, boolean resetLive, int timeout);
```

|   Param   |                                    Description                                    |       Unit      |
| --------- | --------------------------------------------------------------------------------- | --------------- |
| type      | Camera settings                                                                   |                 |
| param     | setting value                                                                     |                 |
| resetLive | Whether to restart LiveStreaming, the default is true                             |                 |
| timeout   | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |                          Description                           |    Note    |
| ----------------------------------------- | ---------- | -------------------------------------------------------------- | ---------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode)                            |            |
| [KEY_TYPE](#FNConstants-GeneralKey)       | String     | Camera settings                                                |            |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | [Special setting conditions](#FNRemoteCamera-setSetting-param) | (Optional) |

<a name="FNRemoteCamera-setSetting-param"></a>
**Special setting conditions (String)**

|                             KEY_PARAMETER                              |                            Description                             |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [PARAM_COMPLETE](#FNConstants-GeneralParameter)                        | Effective immediately                                              |
| [PARAM_RESET_IMMEDIATE](#FNConstants-GeneralParameter)                 | Take effect immediately and the camera is disconnected immediately |
| [PARAM_RESET_AFTER_DISCONNECT](#FNConstants-GeneralParameter)          | Effective after camera is disconnected                             |
| [PARAM_RESET_AFTER_CAMERA_WIFI_RESTART](#FNConstants-GeneralParameter) | Effective after Wifi is reset                                      |
| [PARAM_RESET_AFTER_CAMERA_RESTART](#FNConstants-GeneralParameter)      | Effective after Camera is reboot                                   |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.setSetting(FNConstants.TYPE_WIFI, "TestWifi01|1234567890");
response:
{
    "errorCode": 0,
    "type": "wifi",
    "param": "reset_after_camera_wifi_restart"
}
```

<a name="FNRemoteCamera-deleteFile"></a>
## 2.20 - deleteFile
Delete the specified file, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList)

``` java
// None main thread
public HashMap<String, Object> deleteFile(String srcPath);
public HashMap<String, Object> deleteFile(String srcPath, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| srcPath | specified file path                                                               | millisecond(ms) |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |

**Example:**

``` java
// None main thread
HashMap<String, Object> response = mRemoteCamera.deleteFile("/tmp/DCIM/MOV0001.mp4");
response:
{
    "errorCode": 0
}
```

<a name="FNRemoteCamera-getStreamingPath"></a>
## 2.21 - getStreamingPath
Obtain the specified file stream path

### Attention
- Specified streaming format must be supported by camera, otherwise it is not working

``` java
// None main thread
public HashMap<String, Object> getStreamingPath(String srcPath, String protocol);
public HashMap<String, Object> getStreamingPath(String srcPath, String protocol, int timeout);
```

|  Param   |                                    Description                                    |       Unit      |
| -------- | --------------------------------------------------------------------------------- | --------------- |
| srcPath  | specified file path                                                               |                 |
| protocol | specified streaming format, null means don't specify                              |                 |
| timeout  | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Return (HashMap<String, Object\>)**

|                Key (String)               | Value Type |             Description             |
| ----------------------------------------- | ---------- | ----------------------------------- |
| [KEY_ERROR_CODE](#FNConstants-GeneralKey) | int        | [ErrorCode](#FNConstants-ErrorCode) |
| [KEY_PARAMETER](#FNConstants-GeneralKey)  | String     | File streaming path                 |

**Example:**

``` java
// None main thread, if the camera only supports rtsp, it get the rtsp streaming path no matter protocol is set to null or "http".
HashMap<String, Object> response = mRemoteCamera.getStreamingPath("/tmp/DCIM/MOV0001.mp4", "rtsp");
response:
{
    "errorCode": 0,
    "param": "rtsp://192.168.42.1/tmp/DCIM/MOV0001.mp4"
}
```

<a name="FNRemoteCamera-downloadFile"></a>
## 2.22 - downloadFile
Download specified file, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onFileTransfer] (# OnRemoteCameraListener-onFileTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be downloaded first and then from the top to the bottom.
- Camera thumbnails and files share the same transmission list, you can not download files and thumbnails at the same time.

``` java
// Call in any thread
public void downloadFile(Object userInfo, File destFile, String srcPath, boolean top, int priority, boolean append);
public void downloadFile(Object userInfo, File destFile, String srcPath, boolean top, int priority, boolean append, int timeout);
```

|  Param   |                                    Description                                    |       Unit      |
| -------- | --------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onFileTransfer](#OnRemoteCameraListener-onFileTransfer)  |                 |
| destFile | target file in local                                                              |                 |
| srcPath  | Remoted source path                                                               |                 |
| top      | Insert from the top of the download list                                          |                 |
| priority | Priority, the smaller number is first                                             |                 |
| append   | Resume transmission support, it depends on camera                                 |                 |
| timeout  | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example:**

``` java
// Call in any thread
mRemoteCamera.downloadFile(null, new File("/phone/Download/MOV0001.mp4"), "/tmp/DCIM/MOV0001.mp4", false, 1, true);
mRemoteCamera.downloadFile(null, new File("/phone/Download/MOV0002.mp4"), "/tmp/DCIM/MOV0002.mp4", false, 0, true);
mRemoteCamera.downloadFile(null, new File("/phone/Download/MOV0003.mp4"), "/tmp/DCIM/MOV0003.mp4", false, 0, true);
mRemoteCamera.downloadFile(null, new File("/phone/Download/MOV0004.mp4"), "/tmp/DCIM/MOV0004.mp4", false, -1, true);
mRemoteCamera.downloadFile(null, new File("/phone/Download/MOV0005.mp4"), "/tmp/DCIM/MOV0005.mp4", true, -1, true);

// MOV0001.mp4 There is only 1 task, the first downloading
// MOV0005.mp4 Priority number is the smallest, the second downloading
// MOV0004.mp4 Priority number is the smallest, the third downloading
// MOV0002.mp4 the fourth downloading
// MOV0003.mp4 the fifth downloading
```

<a name="FNRemoteCamera-stopDownloadFile"></a>
## 2.23 - stopDownloadFile
Stop download the specific file or stop all downloading. The file is obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onFileTransfer] (# OnRemoteCameraListener-onFileTransfer), and the details are  in [(Note4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all downoadings, please do not stop it one by one.
- Stop all downloadings do not affect thumbnails downloadings or file uploadings

``` java
// Call in any thread
public void stopDownloadFile(String srcPath, boolean deleteCache);
public void stopDownloadFile(String srcPath, boolean deleteCache, int timeout);
```

|    Param    |                                    Description                                    |       Unit      |
| ----------- | --------------------------------------------------------------------------------- | --------------- |
| srcPath     | Remote source path                                                                |                 |
| deleteCache | clear all cache                                                                   |                 |
| timeout     | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified file download task)：**

``` java
// Call in any thread
stopDownloadFile("/tmp/DCIM/MOV0001.mp4", false);
```

**Example (Stop all file downloadings task)：**

``` java
// Call in any thread
mRemoteCamera.stopDownloadFile(null, false);
```

<a name="FNRemoteCamera-downloadThumb"></a>
## 2.24 - downloadThumb
Download specified file thumbnails, the file can be obtained from [getFileList] (# FNRemoteCamera-getFileList), and the download status is notified by [onThumbTransfer] (# OnRemoteCameraListener-onThumbTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be downloaded first and then from the top to the bottom.
- Camera thumbnails and files share the same transmission list, you can not download files and thumbnails at the same time.

``` java
// Call in any thread
public void downloadThumb(Object userInfo, File destFile, String srcPath, boolean top, int priority);
public void downloadThumb(Object userInfo, File destFile, String srcPath, boolean top, int priority, int timeout);
```

|  Param   |                                    Description                                     |       Unit      |
| -------- | ---------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer) |                 |
| destFile | target thumbnails in local                                                         |                 |
| srcPath  | Remoted source path                                                                |                 |
| top      | Insert from the top of the download list                                           |                 |
| priority | Priority, the smaller number is first                                              |                 |
| timeout  | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants)  | millisecond(ms) |

**Example:**

``` java
// Call in any thread
mRemoteCamera.downloadThumb(null, new File("/phone/Cache/MOV0001.thumb"), "/tmp/DCIM/MOV0001.mp4", false, 1);
mRemoteCamera.downloadThumb(null, new File("/phone/Cache/MOV0002.thumb"), "/tmp/DCIM/MOV0002.mp4", false, 0);
mRemoteCamera.downloadThumb(null, new File("/phone/Cache/MOV0003.thumb"), "/tmp/DCIM/MOV0003.mp4", false, 0);
mRemoteCamera.downloadThumb(null, new File("/phone/Cache/MOV0004.thumb"), "/tmp/DCIM/MOV0004.mp4", false, -1);
mRemoteCamera.downloadThumb(null, new File("/phone/Cache/MOV0005.thumb"), "/tmp/DCIM/MOV0005.mp4", true, -1);

// MOV0001.mp4 There is only 1 task, the first downloading
// MOV0005.mp4 Priority number is the smallest, the second downloading
// MOV0004.mp4 Priority number is the smallest, the third downloading
// MOV0002.mp4 the fourth downloading
// MOV0003.mp4 the fifth downloading
```

<a name="FNRemoteCamera-stopDownloadThumb"></a>
## 2.25 - stopDownloadThumb
Stop download the specific thumbnails or stop all downloading. The file is obtained from [getFileList] (# FNRemoteCamera-getFileList), the download status is notified by [onThumbTransfer](#OnRemoteCameraListener-onThumbTransfer), and the details are  in [(Note4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all downoadings, please do not stop it one by one.
- Stop all downloadings do not affect thumbnails downloadings or file uploadings

``` java
// Call in any thread
public void stopDownloadThumb(String srcPath);
public void stopDownloadThumb(String srcPath, int timeout);
```

|  Param  |                                    Description                                    |       Unit      |
| ------- | --------------------------------------------------------------------------------- | --------------- |
| srcPath | Remoted source path                                                               |                 |
| timeout | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified thumbnail downloading task)：**

``` java
// Call in any thread
stopDownloadThumb("/tmp/DCIM/MOV0001.mp4");
```

**Example (Stop all thumbnails downloading task)：**

``` java
// Call in any thread
mRemoteCamera.stopDownloadThumb(null);
```

<a name="FNRemoteCamera-uploadFile"></a>
## 2.26 - uploadFile
Upload the specified file, the upload status is notified by [onFileTransfer] (# OnRemoteCameraListener-onFileTransfer)

### Attention
- There will be only one file transfer at most. The next task will go on after the last transfer is complete or terminated.
- If there are multiple tasks in the transmission list, the smallest priority number will be uploading first and then from the top to the bottom.
- File uploadings and file downloadings share the same transmission list, you can not uploading files and downloading files at the same time.

``` java
// Call in any thread
public void uploadFile(Object userInfo, File srcFile, String destPath, boolean top, int priority);
public void uploadFile(Object userInfo, File srcFile, String destPath, boolean top, int priority, int timeout);
```

|  Param   |                                    Description                                    |       Unit      |
| -------- | --------------------------------------------------------------------------------- | --------------- |
| userInfo | add any info, return by [onFileTransfer](#OnRemoteCameraListener-onFileTransfer)  |                 |
| srcFile  | target file in local                                                              |                 |
| destPath | Remoted source path                                                               |                 |
| top      | Insert from the top of the upload list                                            |                 |
| priority | Priority, the smaller number is first                                             |                 |
| timeout  | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example:**

``` java
// Call in any thread
mRemoteCamera.uploadFile(null, new File("/phone/Download/MOV0001.mp4"), "/tmp/DCIM/MOV0001.mp4", false, 1);
mRemoteCamera.uploadFile(null, new File("/phone/Download/MOV0002.mp4"), "/tmp/DCIM/MOV0002.mp4", false, 0);
mRemoteCamera.uploadFile(null, new File("/phone/Download/MOV0003.mp4"), "/tmp/DCIM/MOV0003.mp4", false, 0);
mRemoteCamera.uploadFile(null, new File("/phone/Download/MOV0004.mp4"), "/tmp/DCIM/MOV0004.mp4", false, -1);
mRemoteCamera.uploadFile(null, new File("/phone/Download/MOV0005.mp4"), "/tmp/DCIM/MOV0005.mp4", true, -1);

// MOV0001.mp4 There is only 1 task, the first uploading
// MOV0005.mp4 Priority number is the smallest, the second uploading
// MOV0004.mp4 Priority number is the smallest, the third uploading
// MOV0002.mp4 the fourth uploading
// MOV0003.mp4 the fifth uploading
```

<a name="FNRemoteCamera-stopUploadFile"></a>
## 2.27 - stopUploadFile
Stop upload the specific file or stop all uploadings. The upload status is notified by [onFileTransfer] (# OnRemoteCameraListener-onFileTransfer) and details [(Note 4.1)] (# FNDataTransferStatus-Note4.1)

### Attention
- Stop a task, the next task will be started immediately. If you want to stop all uploadings, please do not stop it one by one.
- Stop all uploadings do not affect thumbnails downloadings or file uploadings

``` java
// Call in any thread
public void stopUploadFile(String destPath);
public void stopUploadFile(String destPath, int timeout);
```

|  Param   |                                    Description                                    |       Unit      |
| -------- | --------------------------------------------------------------------------------- | --------------- |
| destPath | Local source path                                                                 |                 |
| timeout  | set timeout value, default is [DEFAULT_TIMEOUT](#FNRemoteCamera-GeneralConstants) | millisecond(ms) |

**Example (Stop the specified file uploading task)：**

``` java
// Call in any thread
mRemoteCamera.stopUploadFile("/phone/Download/MOV0001.mp4");
```

**Example (Stop all file uploading task)：**

``` java
// Call in any thread
mRemoteCamera.stopUploadFile(null);
```

<a name="FNRemoteCamera-actionComplete"></a>
## 2.28 - actionComplete
Complete a notification action similar to [NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE] (# FNConstants-NotificationID), refer to [onNotification] (# OnRemoteCameraListener-onNotification)

``` java
// Call in any thread
public void actionComplete(int notification);
```

|    Param     |   Description   |
| ------------ | --------------- |
| notification | Notification ID |

**Example:**

``` java
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    if (id == FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE) {
        // Waiting for the player to stop
        mRemoteCamera.actionComplete(id);
    }
}
```

<a name="FNRemoteCamera-typeOut"></a>
## 2.29 - typeOut
Acquire the string by the SDK conversion. It will return directly if do not need convert.

``` java
// Call in any thread
public String typeOut(String type);
```

| Param |   Description   |
| ----- | --------------- |
| type  | Camera settings |

**Return (String)**

| typeOut (String) |       Description        |
| ---------------- | ------------------------ |
| ...              | Converted setting string |

**Example:**

``` java
// Call in any thread
String typeOut = mRemoteCamera.typeOut("app_status");
typeOut: "status"
```

<a name="FNRemoteCamera-paramOut"></a>
## 2.30 - paramOut
Acquire the string by the SDK conversion. It will return directly if do not need convert.

### Attention
- type must be a string converted via SDK, please refer to [typeOut] (# FNRemoteCamera-typeOut)

``` java
// Call in any thread
public String paramOut(String type, String param);
```

| Param |       Description        |
| ----- | ------------------------ |
| type  | Camera setting           |
| param | Camera setting parameter |

**Return (String)**

| paramOut (String) |       Description        |
| ----------------- | ------------------------ |
| ...               | Converted setting string |

**Example:**

``` java
// Call in any thread
String typeOut = mRemoteCamera.typeOut("video_cyclic");
typeOut: "video_cyclic"
String paramOut = mRemoteCamera.paramOut(typeOut, "3minutes");
paramOut: "3 min"
```

<a name="OnRemoteCameraListener"></a>
## 3. Camera control monitor - OnRemoteCameraListener

<a name="OnRemoteCameraListener-onNotification"></a>
## 3.1 - onNotification
Monitor various camera notifications, including undefined notifications

``` java
void onNotification(int id, HashMap<String, Object> otherInfo);
```

|   Param   |                                 Description                                 |    Note    |
| --------- | --------------------------------------------------------------------------- | ---------- |
| id        | [NotificationID](#FNConstants-NotificationID)                               |            |
| otherInfo | [Other custom parameters](#OnRemoteCameraListener-onNotification-OtherInfo) | (Optional) |

<a name="OnRemoteCameraListener-onNotification-OtherInfo"></a>
**Other custom parameters (<HashMap<String, Object\>)**

|               Key (String)               | Value Type |                        Description                        |    Note    |
| ---------------------------------------- | ---------- | --------------------------------------------------------- | ---------- |
| [KEY_PARAMETER](#FNConstants-GeneralKey) | Object     | Notification information or original notification content | (Optional) |
| ...                                      | Object     | Other notification information                            | (Optional) |

**Example:**

``` java
// Ambarella
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    switch (id) {
        case FNConstants.NOTIFICATION_UNDEFINED: {
            otherInfo:
            {
                "msg_id": 7,
                "type": "custom_notify",
                "param": "/tmp/DCIM/MOV0001.mp4"
            }
        }
        case FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // Waiting for player stop
            mRemoteCamera.actionComplete(id);
        }
        case FNConstants.NOTIFICATION_STARTING_VIDEO_RECORD: {
            //  notification of start video recording
        }
    }
}
```

``` java
// Novatek
@Override
public void onNotification(int id, HashMap<String, Object> otherInfo) {
    switch (id) {
        case FNConstants.NOTIFICATION_UNDEFINED: {
            otherInfo:
            {
                "param": "<?xml version="1.0" encoding="UTF-8" ?>\n<Function>\n<Cmd>3012</Cmd>\n<Status>0</Status>\n<String>ECOSDEMO00010027</String>\n</Function>"
            }
        }
        case FNConstants.NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE: {
            // Waiting for player stop
            mRemoteCamera.actionComplete(id);
        }
        case FNConstants.NOTIFICATION_STARTING_VIDEO_RECORD: {
            //  notification of start video recording
        }
    }
}
```

<a name="OnRemoteCameraListener-onFileTransfer"></a>
## 3.2 - onFileTransfer
Notifications of File downloading and uploading status 

``` java
void onFileTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, FNDataTransferStatus status);
```

|  Param   |                                            Description                                             |    Note    |
| -------- | -------------------------------------------------------------------------------------------------- | ---------- |
| userInfo | userInfo by [downloadFile](#FNRemoteCamera-downloadFile)、[uploadFile](#FNRemoteCamera-uploadFile) |            |
| destFile | Target file in local                                                                               |            |
| srcPath  | Remoted source path                                                                                |            |
| sizeNow  | Transferred size                                                                                   |            |
| sizeAll  | Total transfer siz, -1 means unknown size                                                          |            |
| fileInfo | [Other file parameters](#OnRemoteCameraListener-onFileTransfer-FileInfo)                           | (Optional) |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                                      |            |

<a name="OnRemoteCameraListener-onFileTransfer-FileInfo"></a>
**Other file parameters (<HashMap<String, String\>)**

|                    Key (String)                    | Value Type |                                   Description                                   |  Unit |    Note    |
| -------------------------------------------------- | ---------- | ------------------------------------------------------------------------------- | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | Video resolution                                                                |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | Video duration                                                                  | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | Video fps                                                                       |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | File permission [(Note3.2.1)](#OnRemoteCameraListener-onFileTransfer-Note3.2.1) |       | (Optional) |
| ...                                                | String     | Other file information                                                          |       | (Optional) |

<a name="OnRemoteCameraListener-onFileTransfer-Note3.2.1"></a>
**Note3.2.1:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` java
@Override
public void onFileTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, FNDataTransferStatus status) {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            {
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
            }
        }
        case DOWNLOADING: {
            // File is downloading
            int progress = (int) (sizeNow * 100 / sizeAll);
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

<a name="OnRemoteCameraListener-onThumbTransfer"></a>
## 3.3 - onThumbTransfer
Notifications of thumbnails downloading

``` java
void onThumbTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, boolean isIdr, FNDataTransferStatus status);
```

|  Param   |                                  Description                                   |    Note    |
| -------- | ------------------------------------------------------------------------------ | ---------- |
| userInfo | userInfo set by [downloadThumb](#FNRemoteCamera-downloadThumb)                 |            |
| destFile | Target file in local                                                           |            |
| srcPath  | Remoted source path                                                            |            |
| sizeNow  | Transferred size                                                               |            |
| sizeAll  | Total transfer size, -1 means unknown size                                     |            |
| fileInfo | [Other file parameters](#OnRemoteCameraListener-onThumbTransfer-FileInfo)      | (Optional) |
| isIdr    | is idr frame? [(Note3.3.1)](#OnRemoteCameraListener-onThumbTransfer-Note3.3.1) |            |
| status   | [FNDataTransferStatus](#FNDataTransferStatus)                                  |            |

<a name="OnRemoteCameraListener-onThumbTransfer-Note3.3.1"></a>
**Note3.3.1:** &ensp; It needs to be convert if it is idr frame.

<a name="OnRemoteCameraListener-onThumbTransfer-FileInfo"></a>
**Other file parameters (<HashMap<String, String\>)**

|                    Key (String)                    | Value Type |                                   Description                                    |  Unit |    Note    |
| -------------------------------------------------- | ---------- | -------------------------------------------------------------------------------- | ----- | ---------- |
| [VALUE_FILE_RESOLUTION](#FNConstants-GeneralValue) | String     | Video resolution                                                                 |       | (Optional) |
| [VALUE_FILE_DURATION](#FNConstants-GeneralValue)   | String     | Video duration                                                                   | 秒(s) | (Optional) |
| [VALUE_FILE_FPS](#FNConstants-GeneralValue)        | String     | Video fps                                                                        |       | (Optional) |
| [VALUE_FILE_PERMISSION](#FNConstants-GeneralValue) | String     | File permission [(Note3.3.2)](#OnRemoteCameraListener-onThumbTransfer-Note3.3.2) |       | (Optional) |
| ...                                                | String     | Other file information                                                           |       | (Optional) |

<a name="OnRemoteCameraListener-onThumbTransfer-Note3.3.2"></a>
**Note3.3.2:** &ensp;[VALUE_PERMISSION_READONLY](#FNConstants-GeneralValue)

**Example:**

``` java
@Override
public void onThumbTransfer(Object userInfo, File destFile, String srcPath, long sizeNow, long sizeAll, HashMap<String, String> fileInfo, boolean isIdr, FNDataTransferStatus status) {
    switch (status) {
        case DOWNLOADED: {
            fileInfo:
            {
                "resolution": "1920x1080",
                "duration": "30",
                "fps": "30",
                "permission": "readonly"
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

<a name="OnRemoteCameraListener-onCameraUnstableAndReconnectSuccess"></a>
## 3.4 - onCameraUnstableAndReconnectSuccess
Connection is instable, SDK auto reconnects/disconnects successfully

### Attention
- All transmissions will be stopped because there are a complete disconnection and the connection.

``` java
void onCameraUnstableAndReconnectSuccess();
```

**Example:**

``` java
@Override
public void onCameraUnstableAndReconnectSuccess() {
    // Camera connection is unstable, refresh UI All transfers have stopped after reconnecting successfully
}
```

<a name="OnRemoteCameraListener-onDisconnected"></a>
## 3.5 - onDisconnected
The connection is not stable, the SDK has been disconnected

### Attention
- Because the SDK has been disconnected, you must reconnect it, please refer to [connect] (# FNRemoteCamera-connect)

``` java
void onDisconnected();
```

**Example:**

``` java
@Override
public void onDisconnected() {
    // Camera connection is unstable, refresh UI All transfers have stopped
}
```

<a name="FNDataTransferStatus"></a>
## 4. Transfer status - FNDataTransferStatus
Status of file and thumbnails transferring

``` java
public enum FNDataTransferStatus {
    DOWNLOADING,
    DOWNLOADED,
    DOWNLOAD_STOP,
    DOWNLOAD_CANNOT_STOP,
    DOWNLOAD_FILE_CREATE_FAIL,
    DOWNLOAD_SOURCE_NOT_FOUND,
    DOWNLOAD_NOT_SUPPORT,
    DOWNLOAD_FAIL,
    UPLOADING,
    UPLOADED,
    UPLOAD_STOP,
    UPLOAD_CANNOT_STOP,
    UPLOAD_SOURCE_NOT_FOUND,
    UPLOAD_NOT_SUPPORT,
    UPLOAD_FAIL
}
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

``` java
public static final int CONNECTION_PROTOCOL_WIFI = 1 << 0;
public static final int CONNECTION_PROTOCOL_P2P = 1 << 1;
public static final int CONNECTION_PROTOCOL_BLE = 1 << 2;

public static final String KEY_IP = "IP";
public static final String KEY_MAC = "MAC";
public static final String KEY_SSID = "SSID";
public static final String KEY_TYPE = "TYPE";
public static final String KEY_MSG = "MSG";
public static final String KEY_NAME = "NAME";
public static final String KEY_UID = "UID";
public static final String KEY_PROTOCOL = "PROTOCOL";

public static final String TYPE_UNKNOWN = "UNKNOWN";
public static final String TYPE_AMBA = "AMBA";
public static final String TYPE_NOVATEK = "NOVATEK";
public static final String TYPE_OTUS = "OTUS";
public static final String TYPE_AIT = "AIT";
public static final String TYPE_ICATCH = "ICATCH";

public static final String PROTOCOL_WIFI = "WIFI";
public static final String PROTOCOL_P2P = "P2P";
public static final String PROTOCOL_BLE = "BLE";

public static final int DEFAULT_MIN_SCAN_PERIOD = 2000;  // 2 sec
```

<a name="FNRemoteDiscovery-getInstance"></a>
## 5.1 - getInstance
Get the instance object of FNRemoteDiscovery 

``` java
// Call in any thread
public static FNRemoteDiscovery getInstance(Context context);
```

|  Param  | Description |
| ------- | ----------- |
| context | app Context |

**Example:**

``` java
// Call in any thread
FNRemoteDiscovery mRemoteDiscovery = FNRemoteDiscovery.getInstance(context);
```

<a name="FNRemoteDiscovery-setConnectionProtocol"></a>
## 5.2 - setConnectionProtocol
Set discovery protocol

### Attention
- Must be used before [registerListener] (# FNRemoteDiscovery-registerListener), or after [[UnregisterListener] (# FNRemoteDiscovery-unregisterListener)) and [OnRemoteDiscoveryListener] (#OnRemoteDiscoveryListener)
``` java
// Call in any thread
public void setConnectionProtocol(int connectionProtocol);
```

|       Param        |                                                                               Description                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| connectionProtocol | set discovery protocol, default is [CONNECTION_PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants) &#124; [CONNECTION_PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants) |

**Example:**

``` java
// Call in any thread
mRemoteDiscovery.setConnectionProtocol(FNRemoteDiscovery.CONNECTION_PROTOCOL_WIFI | FNRemoteDiscovery.CONNECTION_PROTOCOL_P2P);
```

<a name="FNRemoteDiscovery-setScanPeriod"></a>
## 5.3 - setScanPeriod
Set the scan interval

### Attention
- The minimum of scan interval is [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants)

``` java
// Call in any thread
public void setScanPeriod(int scanPeriod);
```

|   Param    |                                             Description                                              |       Unit      |
| ---------- | ---------------------------------------------------------------------------------------------------- | --------------- |
| scanPeriod | Set the scan interval, the minimum is [DEFAULT_MIN_SCAN_PERIOD](#FNRemoteDiscovery-GeneralConstants) | millisecond(ms) |

**Example:**

``` java
// Call in any thread
mRemoteDiscovery.setScanPeriod(2000);
```

<a name="FNRemoteDiscovery-scanAllDevice"></a>
## 5.4 - scanAllDevice
Scan the all devices

### Attention
- Other devices except the current connected wifi device may not be scanned if scanning interval is too short, it is not recommended to set scan interval less than 1 second or instead of long scan [registerListener] (# FNRemoteDiscovery-registerListener).
- This API takes lots of time and do not call in main thread

``` java
// None main thread
public ArrayList<HashMap<String, String>> scanAllDevice(int scanTimeout);
```

|    Param    |      Description       |       Unit      |
| ----------- | ---------------------- | --------------- |
| scanTimeout | Specify this scan time | millisecond(ms) |

**Return (ArrayList<HashMap<String, String\>\>)**

|                     Key (String)                    | Value Type |                                 Description                                  |    Note    |
| --------------------------------------------------- | ---------- | ---------------------------------------------------------------------------- | ---------- |
| [KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | String     | Device IP                                                                    |            |
| [KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | String     | Device MAC                                                                   |            |
| [KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | String     | Device WiFi SSID                                                             | (Optional) |
| [KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | String     | Device manufactory [(Note5.4.1)](#FNRemoteDiscovery-scanAllDevice-Note5.4.1) | (Optional) |
| [KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | String     | Device information                                                           | (Optional) |
| [KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | String     | Device name, BLE name                                                        | (Optional) |
| [KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | String     | Device UID                                                                   | (Optional) |
| [KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | String     | Discovery protocol [(Note5.4.2)](#FNRemoteDiscovery-scanAllDevice-Note5.4.2) |            |

<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.1"></a>
**Note5.4.1:** &ensp;[TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="FNRemoteDiscovery-scanAllDevice-Note5.4.2"></a>
**Note5.4.2:** &ensp;[PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**Example:**

``` java
// None main thread
ArrayList<HashMap<String, String>> deviceList = mRemoteDiscovery.scanAllDevice(1000);
deviceList:
[
    {
        "IP": "192.168.0.1",
        "MAC": "AA:BB:CC:DD:EE:FF",
        "SSID": "TestWiFi",
        "TYPE": "UNKNOWN",
        "PROTOCOL": "WIFI"
    },
    {
        "IP": "192.168.0.101",
        "MAC": "GG:HH:II:JJ:KK:LL",
        "MSG": "SDV360_T3",
        "TYPE": "OTUS",
        "UID": "zxcvbnmasdfghjkl",
        "PROTOCOL": "P2P"
    },
    {
        "IP": "ble:MM:NN:OO:PP:QQ:RR",
        "MAC": "MM:NN:OO:PP:QQ:RR",
        "NAME": "BLECamera",
        "TYPE": "AMBA",
        "PROTOCOL": "BLE"
    }
]
```

<a name="FNRemoteDiscovery-registerListener"></a>
## 5.5 - registerListener
Register [OnRemoteDiscoveryListener] (# OnRemoteDiscoveryListener) for a long time to monitor, support multiple registration, unregister it while it is not in use, please refer to [unregisterListener] (# FNRemoteDiscovery-unregisterListener)

``` java
// Call in any thread
public synchronized void registerListener(OnRemoteDiscoveryListener listener);
```

|  Param   |                              Description                              |
| -------- | --------------------------------------------------------------------- |
| listener | Instantiation [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) |

**Example:**

``` java
OnRemoteDiscoveryListener mRemoteDiscoveryListener = new OnRemoteDiscoveryListener() {
    @Override
    public void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList) {

    }
};
// Call in any thread
mRemoteDiscovery.registerListener(mRemoteDiscoveryListener);
```

<a name="FNRemoteDiscovery-unregisterListener"></a>
## 5.6 - unregisterListener
Unregister [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener)

``` java
// Call in any thread
public synchronized void unregisterListener(OnRemoteDiscoveryListener listener);
```

|  Param   |                              Description                              |
| -------- | --------------------------------------------------------------------- |
| listener | Instantiation [OnRemoteDiscoveryListener](#OnRemoteDiscoveryListener) |

**Example:**

``` java
// Call in any thread
mRemoteDiscovery.unregisterListener(mRemoteDiscoveryListener);
```

<a name="FNRemoteDiscovery-startOtusP2pServer"></a>
## 5.7 - startOtusP2pServer
Enable the Otus P2P server function

``` java
// Call in any thread
public void startOtusP2pServer(String domainName, OnOtusP2pListener listener);
```

|   Param    |                      Description                      |
| ---------- | ----------------------------------------------------- |
| domainName | Otus Domain                                           |
| listener   | Instantiation [OnOtusP2pListener](#OnOtusP2pListener) |

**Example:**

``` java
String domainName = "domain_name";
OnOtusP2pListener mOtusP2pListener = new OnOtusP2pListener() {
    @Override
    public void onOtusP2pError(FNOtusP2pInfo info, int error) {

    }
});
// Call in any thread
mRemoteDiscovery.startOtusP2pServer(domainName, mOtusP2pListener);
```

<a name="FNRemoteDiscovery-stopOtusP2pServer"></a>
## 5.8 - stopOtusP2pServer
Disable the Otus P2P server function

### Attention
- All devices are using p2p connection will be disconnected by closing the P2P server.

``` java
// Call in any thread
public void stopOtusP2pServer();
```

**Example:**

``` java
// Call in any thread
mRemoteDiscovery.stopOtusP2pServer();
```

<a name="FNRemoteDiscovery-setOtusP2pUids"></a>
## 5.9 - setOtusP2pUids
Set the Otus P2P Pairing List to let P2P Server establish a P2P channel

### Attention
- Set the pairing list again. The new paired object[FNOtusP2pInfo] (# FNOtusP2pInfo) in new list will be paired and the missing one will be disconnected.

``` java
// Call in any thread
public void setOtusP2pUids(FNOtusP2pInfo... infos);
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| infos | [FNOtusP2pInfo](#FNOtusP2pInfo) Paired objects list |

**Example:**

``` java
FNOtusP2pInfo info1 = new FNOtusP2pInfo("AA:BB:CC:DD:EE:FF", "zxcvbnmasdfghjkl", "12345678");
FNOtusP2pInfo info2 = new FNOtusP2pInfo("GG:HH:II:JJ:KK:LL", "qwertyuiopasdfgh");
// Call in any thread
mRemoteDiscovery.setOtusP2pUids(info1, info2);
```

<a name="OnRemoteDiscoveryListener"></a>
## 6. Scan devices listener - OnRemoteDiscoveryListener
OnRemoteDiscoveryListener will return all devices.

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated"></a>
## 6.1 - onDeviceListUpdated

``` java
void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList);
```

|   Param    |                               Description                                |
| ---------- | ------------------------------------------------------------------------ |
| deviceList | [Device list](#OnRemoteDiscoveryListener-onDeviceListUpdated-DeviceList) |

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-DeviceList"></a>
**Device list (ArrayList<HashMap<String, String\>\>)**

|                     Key (String)                    | Value Type |                                        Description                                         |    Note    |
| --------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------ | ---------- |
| [KEY_IP](#FNRemoteDiscovery-GeneralConstants)       | String     | Device IP                                                                                  |            |
| [KEY_MAC](#FNRemoteDiscovery-GeneralConstants)      | String     | Device MAC                                                                                 |            |
| [KEY_SSID](#FNRemoteDiscovery-GeneralConstants)     | String     | Device WiFi SSID                                                                           | (Optional) |
| [KEY_TYPE](#FNRemoteDiscovery-GeneralConstants)     | String     | Device manufactory [(Note6.1.1)](#OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.1) | (Optional) |
| [KEY_MSG](#FNRemoteDiscovery-GeneralConstants)      | String     | Device information                                                                         | (Optional) |
| [KEY_NAME](#FNRemoteDiscovery-GeneralConstants)     | String     | Device name, BLE name                                                                      | (Optional) |
| [KEY_UID](#FNRemoteDiscovery-GeneralConstants)      | String     | Device UID                                                                                 | (Optional) |
| [KEY_PROTOCOL](#FNRemoteDiscovery-GeneralConstants) | String     | Scan protocol [(Note6.1.2)](#OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.2)      |            |

<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.1"></a>
**Note6.1.1:** &ensp;[TYPE_UNKNOWN](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AMBA](#FNRemoteDiscovery-GeneralConstants)、[TYPE_NOVATEK](#FNRemoteDiscovery-GeneralConstants)、[TYPE_OTUS](#FNRemoteDiscovery-GeneralConstants)、[TYPE_AIT](#FNRemoteDiscovery-GeneralConstants)、[TYPE_ICATCH](#FNRemoteDiscovery-GeneralConstants)  
<a name="OnRemoteDiscoveryListener-onDeviceListUpdated-Note6.1.2"></a>
**Note6.1.2:** &ensp;[PROTOCOL_WIFI](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_P2P](#FNRemoteDiscovery-GeneralConstants)、[PROTOCOL_BLE](#FNRemoteDiscovery-GeneralConstants)

**Example:**

``` java
@Override
public void onDeviceListUpdated(ArrayList<HashMap<String, String>> deviceList) {
    deviceList:
    [
        {
            "IP": "192.168.0.1",
            "MAC": "AA:BB:CC:DD:EE:FF",
            "SSID": "TestWiFi",
            "TYPE": "UNKNOWN",
            "PROTOCOL": "WIFI"
        },
        {
            "IP": "192.168.0.101",
            "MAC": "GG:HH:II:JJ:KK:LL",
            "MSG": "SDV360_T3",
            "TYPE": "OTUS",
            "UID": "zxcvbnmasdfghjkl",
            "PROTOCOL": "P2P"
        },
        {
            "IP": "ble:MM:NN:OO:PP:QQ:RR",
            "MAC": "MM:NN:OO:PP:QQ:RR",
            "NAME": "BLECamera",
            "TYPE": "AMBA",
            "PROTOCOL": "BLE"
        }
    ]
}
```

<a name="OnOtusP2pListener"></a>
## 7. Otus P2P server listener - OnOtusP2pListener
OnOtusP2pListener will return all pairing object and pairing error information of Otus P2P.

<a name="OnOtusP2pListener-onOtusP2pError"></a>
## 7.1 - onOtusP2pError

``` java
void onOtusP2pError(FNOtusP2pInfo info, int error);
```

| Param |                     Description                     |
| ----- | --------------------------------------------------- |
| info  | [Otus P2P pairing object](#FNOtusP2pInfo)           |
| error | [Otus P2P ErrorCode](#FNConstants-OtusP2PErrorCode) |

**Example:**

``` java
@Override
public void onOtusP2pError(FNOtusP2pInfo info, int error) {
    info: ["mac": "AA:BB:CC:DD:EE:FF", "uid": "zxcvbnmasdfghjkl", "password": "12345678"]
    switch (error) {
        case FNConstants.OTUS_P2P_AUTH_ERROR: {
            // Password of Otus P2P pairing object is wrong
        }
    }
}
```

<a name="FNOtusP2pInfo"></a>
## 8. Otus P2P pairing object - FNOtusP2pInfo
Otus P2P pairing object is set to [setOtusP2pUids](#FNRemoteDiscovery-setOtusP2pUids) and Otus P2P server try to establish a P2P channel

``` java
// Call in any thread
public FNOtusP2pInfo(String mac, String uid);
public FNOtusP2pInfo(String mac, String uid, String password);
```

|  Param   |              Description               |
| -------- | -------------------------------------- |
| mac      | P2P pairing MAC                        |
| uid      | P2P pairing UID                        |
| password | P2P pairing password，default is empty |

**Example:**

``` java
// Call in any thread
FNOtusP2pInfo info1 = new FNOtusP2pInfo("GG:HH:II:JJ:KK:LL", "qwertyuiopasdfgh");
FNOtusP2pInfo info2 = new FNOtusP2pInfo("AA:BB:CC:DD:EE:FF", "zxcvbnmasdfghjkl", "12345678");
```

<a name="FNConstants"></a>
## 9. General parameters - FNConstants

<a name="FNConstants-ErrorCode"></a>
## 9.1 ErrorCode

``` java
public static final int ERROR_UNDEFINED = -1;
public static final int ERROR_NOT_SUPPORT = -2;
public static final int ERROR_INVALID_TOKEN = -3;
public static final int ERROR_COMMAND_TIMEOUT = -4;
public static final int ERROR_SEND_COMMAND_ERROR = -5;
public static final int ERROR_RECEIVED_COMMAND_ERROR = -6;
public static final int ERROR_SESSION_START_FAIL = -7;
public static final int ERROR_REACH_MAX_CLIENT = -8;
public static final int ERROR_NO_MORE_SPACE = -9;
public static final int ERROR_FILE_READ_ONLY = -10;
public static final int ERROR_FILE_ERROR = -11;
public static final int ERROR_INVALID_PATH = -12;
public static final int ERROR_SYSTEM_BUSY = -13;
public static final int ERROR_CARD_ERROR = -14;
public static final int ERROR_CARD_REMOVED = -15;
public static final int ERROR_FW_ERROR = -16;
public static final int ERROR_HDMI_INSERTED = -17;
public static final int ERROR_CONFIG_FILE_NOT_EXIST = -18;
public static final int ERROR_DIR_EXIST = -19;
public static final int ERROR_FOLDER_FULL = -20;
public static final int ERROR_PERMISSION_DENIED = -21;
public static final int ERROR_AUTHENTICATION_FAILED = -22;
public static final int ERROR_DELETE_FAILED = -23;
public static final int ERROR_BATTERY_LOW = -24;
public static final int ERROR_PIV_NOT_ALLOWED = -25;
public static final int ERROR_FORCE_STOP = -26;
public static final int ERROR_READY_FOR_REBOOT = -27;
public static final int ERROR_FILE_DOWNLOADING = -28;
public static final int ERROR_MODE_ERROR = -29;
public static final int ERROR_RECORDING_OPERATION = -30;
public static final int ERROR_WIFI_DISABLED = -31;
```

<a name="FNConstants-NotificationID"></a>
## 9.2 Notification ID

``` java
public static final int NOTIFICATION_UNDEFINED = 0;
public static final int NOTIFICATION_NEW_MW_STATE_PREVIEW = 1;
public static final int NOTIFICATION_SESSION_DISCON_MANUAL_OP = 2;
public static final int NOTIFICATION_RES_HDMI_INSERT = 3;
public static final int NOTIFICATION_STORAGE_RUNOUT = 4;
public static final int NOTIFICATION_STORAGE_IO_ERROR = 5;
public static final int NOTIFICATION_MEMORY_RUNOUT = 6;
public static final int NOTIFICATION_REACH_INDEX_LIMIT = 7;
public static final int NOTIFICATION_REACH_FILE_LIMIT = 8;
public static final int NOTIFICATION_CARD_REMOVED = 9;
public static final int NOTIFICATION_CANNOT_ISSUE_PIV = 10;
public static final int NOTIFICATION_BOSS_BOOT_READY = 11;
public static final int NOTIFICATION_BOSS_NET_RECONNECTED = 12;
public static final int NOTIFICATION_FW_UPGRADE_COMPLETE = 13;
public static final int NOTIFICATION_GET_FILE_COMPLETE = 14;
public static final int NOTIFICATION_PUT_FILE_COMPLETE = 15;
public static final int NOTIFICATION_PUT_FILE_FAIL = 16;
public static final int NOTIFICATION_DISCONNECT_HDMI = 17;
public static final int NOTIFICATION_DISCONNECT_SHUTDOWN = 18;
public static final int NOTIFICATION_STARTING_VIDEO_RECORD = 19;
public static final int NOTIFICATION_VIDEO_RECORD_COMPLETE = 20;
public static final int NOTIFICATION_PHOTO_TAKEN = 21;
public static final int NOTIFICATION_CONTINUE_CAPTURE_START = 22;
public static final int NOTIFICATION_CONTINUE_CAPTURE_STOP = 23;
public static final int NOTIFICATION_CONTINUE_BURST_START = 24;
public static final int NOTIFICATION_CONTINUE_BURST_COMPLETE = 25;
public static final int NOTIFICATION_LOW_BATTERY_WARNING = 26;
public static final int NOTIFICATION_LOW_STORAGE_WARNING = 27;
public static final int NOTIFICATION_TIMELAPSE_VIDEO_STATUS = 28;
public static final int NOTIFICATION_TIMELAPSE_PHOTO_STATUS = 29;
public static final int NOTIFICATION_CAMERA_CONNECT_TO_PC = 30;
public static final int NOTIFICATION_LOG_UPDATED = 31;
public static final int NOTIFICATION_POWER_MODE_CHANGE = 32;
public static final int NOTIFICATION_VF_START = 33;
public static final int NOTIFICATION_VF_STOP = 34;
public static final int NOTIFICATION_AUTO_FILE_DELETE = 35;
public static final int NOTIFICATION_LOW_SPEED_CARD = 36;
public static final int NOTIFICATION_QUERY_SESSION_HOLDER = 37;
public static final int NOTIFICATION_MIC_ON = 38;
public static final int NOTIFICATION_MIC_OFF = 39;
public static final int NOTIFICATION_POWER_OFF = 40;
public static final int NOTIFICATION_REMOVE_BY_USER = 41;
public static final int NOTIFICATION_FILE_PROTECT_OFF = 42;
public static final int NOTIFICATION_FILE_PROTECT_ON = 43;
public static final int NOTIFICATION_AUTO_FILE_CYCLIC = 44;
public static final int NOTIFICATION_CHANGE_PHOTO_MODE = 45;
public static final int NOTIFICATION_CHANGE_VIDEO_MODE = 46;
public static final int NOTIFICATION_CHANGE_PLAYBACK_MODE = 47;
public static final int NOTIFICATION_CHANGE_PARKING_MONITOR_ON = 48;
public static final int NOTIFICATION_CHANGE_PARKING_MONITOR_OFF = 49;
public static final int NOTIFICATION_HEARTBEAT = 50;
public static final int NOTIFICATION_DISCONNECT = 51;
public static final int NOTIFICATION_LIVEVIEW_RESET = 52;
public static final int NOTIFICATION_CARD_INSERTED = 53;
public static final int NOTIFICATION_CARD_ERROR = 54;
public static final int NOTIFICATION_BATTERY_LEVEL_CHANGED = 55;
public static final int NOTIFICATION_PHOTO_SELFTIMER_COUNT = 56;
public static final int NOTIFICATION_CAR_GO_FORWARD = 57;
public static final int NOTIFICATION_CAR_GO_BACKWARD = 58;
public static final int NOTIFICATION_VF_STOP_WITH_ACTION_COMPLETE = 59;
public static final int NOTIFICATION_RECORD_FAIL = 60;
public static final int NOTIFICATION_CHECK_AUTO_RECORD = 61;
public static final int NOTIFICATION_REMIND_TO_STOP_DOWNLOAD_IN_LIVE_STREAMING = 62;
public static final int NOTIFICATION_EVENT_FOLDER_FULL = 63;
```

<a name="FNConstants-GeneralKey"></a>
## 9.3 General Key

``` java
public static final String KEY_ERROR_CODE = "errorCode";
public static final String KEY_TYPE = "type";
public static final String KEY_PARAMETER = "param";
public static final String KEY_PERMISSION = "permission";
public static final String KEY_SETTINGINFOS = "settinginfos";
public static final String KEY_OPTIONS = "options";
public static final String KEY_COUNT = "count";
public static final String KEY_DESCRIPTION = "description";
public static final String KEY_RTSP_TRANSPORT = "rtsp_transport";
public static final String KEY_LIMIT_LENGTH = "limit_length";
public static final String KEY_LIMIT_CHARACTER = "limit_character";
public static final String KEY_ALLOW_EMPTY_PASSWORD = "allow_empty_password";
```

<a name="FNConstants-GeneralValue"></a>
## 9.4 General Value

``` java
public static final String VALUE_PERMISSION_READONLY = "readonly";
public static final String VALUE_PERMISSION_SETTABLE = "settable";
public static final String VALUE_PERMISSION_MULTIPLE_SETTABLE = "multiple_settable";
public static final String VALUE_PERMISSION_WRITEONLY = "setonly";
public static final String VALUE_FILE_NAME = "name";
public static final String VALUE_FILE_PATH = "path";
public static final String VALUE_FILE_DATE = "date";
public static final String VALUE_FILE_SIZE = "size";
public static final String VALUE_FILE_RESOLUTION = "resolution";
public static final String VALUE_FILE_DURATION = "duration";
public static final String VALUE_FILE_FPS = "fps";
public static final String VALUE_FILE_PERMISSION = "permission";
public static final String VALUE_RTMP_TYPE_OFF = "off";
public static final String VALUE_RTMP_TYPE_YOUTUBE = "youtube";
public static final String VALUE_RTMP_TYPE_EASYLIVE = "easylive";
public static final String VALUE_RTMP_TYPE_FACEBOOK = "facebook";
public static final String VALUE_RTMP_STATUS_DISCONNECT = "disconnect";
public static final String VALUE_RTMP_STATUS_CONNECTING = "connecting";
public static final String VALUE_RTMP_STATUS_CONNECTED = "connected";
public static final String VALUE_RTMP_STATUS_RECONNECTING = "reconnecting";
public static final String VALUE_RTMP_STATUS_STREAMING_FAIL = "streaming_fail";
public static final String VALUE_P2P_TYPE_OFF = "off";
public static final String VALUE_P2P_TYPE_OTUS = "otus";
public static final String VALUE_P2P_STATUS_DISCONNECT = "disconnect";
public static final String VALUE_P2P_STATUS_CONNECTING = "connecting";
public static final String VALUE_P2P_STATUS_CONNECTED = "connected";
public static final String VALUE_P2P_STATUS_RECONNECTING = "reconnecting";
public static final String VALUE_P2P_STATUS_CONNECT_FAIL = "connect_fail";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_IOS_PRODUCT = "ios_product";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_IOS_DEVELOPMENT = "ios_development";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_GOOGLE = "android_google";
public static final String VALUE_PUSH_NOTIFICATION_TYPE_ANDROID_BAIDU = "android_baidu";
```

<a name="FNConstants-GeneralParameter"></a>
## 9.5 General Parameter

``` java
public static final String PARAM_COMPLETE = "complete";
public static final String PARAM_RESET_IMMEDIATE = "reset_immediate";
public static final String PARAM_RESET_AFTER_DISCONNECT = "reset_after_disconnect";
public static final String PARAM_RESET_AFTER_CAMERA_WIFI_RESTART = "reset_after_camera_wifi_restart";
public static final String PARAM_RESET_AFTER_CAMERA_RESTART = "reset_after_camera_restart";
```

<a name="FNConstants-GeneralType"></a>
## 9.6 General Type

``` java
// Video Settings
public static final String TYPE_VIDEO_RESOLUTION = "video_resolution";
public static final String TYPE_VIDEO_QUALITY = "video_quality";
public static final String TYPE_VIDEO_TIMELAPSE = "video_timelapse";
public static final String TYPE_VIDEO_TIMELAPSE_DURATION = "video_timelapse_duration";
public static final String TYPE_VIDEO_SLOWMOTION = "video_slowmotion";
public static final String TYPE_VIDEO_STAMP = "video_stamp";
public static final String TYPE_VIDEO_STAMP_DATE = "video_stamp_date";
public static final String TYPE_VIDEO_STAMP_TIME = "video_stamp_time";
public static final String TYPE_VIDEO_STAMP_DRIVERID = "video_stamp_driverid";
public static final String TYPE_VIDEO_HDR = "video_hdr";
public static final String TYPE_VIDEO_AUDIO = "video_audio";
public static final String TYPE_VIDEO_MOTION_DET = "video_motion_det";
public static final String TYPE_AUTO_RECORD = "auto_record";
public static final String TYPE_VIDEO_CYCLIC = "video_cyclic";
public static final String TYPE_LIVE_RESOLUTION = "live_resolution";
public static final String TYPE_VIDEO_BITRATE = "video_bitrate";
public static final String TYPE_LIVE_BITRATE = "live_bitrate";
public static final String TYPE_PIP_STYLE = "pip_style";
public static final String TYPE_VIDEO_FISHEYE_MODE = "video_fisheye_mode";
public static final String TYPE_VIDEO_WDR = "video_wdr";

// Photo Settings
public static final String TYPE_PHOTO_RESOLUTION = "photo_resolution";
public static final String TYPE_PHOTO_QUALITY = "photo_quality";
public static final String TYPE_PHOTO_TIMELAPSE = "photo_timelapse";
public static final String TYPE_PHOTO_STAMP = "photo_stamp";
public static final String TYPE_PHOTO_STAMP_DATE = "photo_stamp_date";
public static final String TYPE_PHOTO_STAMP_TIME = "photo_stamp_time";
public static final String TYPE_PHOTO_STAMP_DRIVERID = "photo_stamp_driverid";
public static final String TYPE_CAPTURE_MODE = "capture_mode";
public static final String TYPE_CONTINUE_SHOT = "continue_shot";
public static final String TYPE_PHOTO_BURST = "photo_burst";
public static final String TYPE_PHOTO_SELFTIMER = "photo_selftimer";
public static final String TYPE_PHOTO_FISHEYE_MODE = "photo_fisheye_mode";
public static final String TYPE_PHOTO_WDR = "photo_wdr";
public static final String TYPE_PHOTO_EV = "photo_ev";

// GPS Settings
public static final String TYPE_GPS = "gps";
public static final String TYPE_GPS_VOICE = "gps_voice";
public static final String TYPE_FCWS = "fcws";
public static final String TYPE_LDWS = "ldws";

// Other Settings
public static final String TYPE_MODE = "mode";
public static final String TYPE_FISHEYE_MODE = "fisheye_mode";
public static final String TYPE_STAMP = "stamp";
public static final String TYPE_EV = "ev";
public static final String TYPE_DUAL_STREAMS = "dual_streams";
public static final String TYPE_CAMERA_CLOCK = "camera_clock";
public static final String TYPE_CAMERA_DATE = "camera_date";
public static final String TYPE_CAMERA_TIME = "camera_time";
public static final String TYPE_WIFI = "wifi";
public static final String TYPE_WIFI_SSID = "wifi_ssid";
public static final String TYPE_WIFI_PASSWORD = "wifi_password";
public static final String TYPE_WIFI_ENABLE = "wifi_enable";
public static final String TYPE_DRIVERID = "driverid";
public static final String TYPE_AUTO_POWEROFF = "auto_poweroff";
public static final String TYPE_SENSOR_SENSITIVITY = "sensor_sensitivity";
public static final String TYPE_TV_MODE = "tv_mode";
public static final String TYPE_FORMAT = "format";
public static final String TYPE_LANGUAGE = "language";
public static final String TYPE_CAMERA_RESET = "camera_reset";
public static final String TYPE_WIFI_RECONNECT = "wifi_reconnect";
public static final String TYPE_VIDEO_STREAM_TYPE = "video_stream_type";
public static final String TYPE_STREAM_TYPE = "stream_type";
public static final String TYPE_FILE_PROTECT = "file_protect";
public static final String TYPE_WIFI_STATION = "wifi_station";
public static final String TYPE_WIFI_STATION_SSID = "wifi_station_ssid";
public static final String TYPE_WIFI_STATION_PASSWORD = "wifi_station_password";
public static final String TYPE_WIFI_STATION_TIMEOUT = "wifi_station_timeout";
public static final String TYPE_WIFI_MODE = "wifi_mode";
public static final String TYPE_ZOOM_MAX = "zoom_max";
public static final String TYPE_ZOOM_CURRENT = "zoom_current";
public static final String TYPE_SENSOR_ROTATE = "sensor_rotate";
public static final String TYPE_BACK_SENSOR_ROTATE = "back_sensor_rotate";
public static final String TYPE_SHARPNESS = "sharpness";
public static final String TYPE_COLOR = "color";
public static final String TYPE_ISO = "iso";
public static final String TYPE_WB = "wb";
public static final String TYPE_VOLUME = "volume";
public static final String TYPE_PARKING_MONITOR = "parking_monitor";
public static final String TYPE_BUTTON_SOUND = "button_sound";
public static final String TYPE_RECORDING_SETTING = "recording_setting";
public static final String TYPE_HTTP_DOWNLOAD_PORT = "http_download_port";
public static final String TYPE_HTTP_PLAYBACK_PORT = "http_playback_port";
public static final String TYPE_VIDEO_DELAY_POWER_OFF = "video_delay_power_off";
public static final String TYPE_VIDEO_EV = "video_ev";
public static final String TYPE_AUTO_SCREEN_POWEROFF = "auto_screen_poweroff";
public static final String TYPE_UPDATE_FIRMWARE = "update_firmware";
public static final String TYPE_LIGHT_FREQUENCY = "light_frequency";
public static final String TYPE_RTMP_STREAM_ID = "rtmp_stream_id";
public static final String TYPE_RTMP_STREAM_ID_YOUTUBE = "rtmp_stream_id_youtube";
public static final String TYPE_RTMP_STREAM_ID_FACEBOOK = "rtmp_stream_id_facebook";
public static final String TYPE_RTMP_STREAM_ID_EASYLIVE = "rtmp_stream_id_easylive";
public static final String TYPE_RTMP_ENABLE = "rtmp_enable";
public static final String TYPE_RTMP_STATUS = "rtmp_status";
public static final String TYPE_STREAM_CHANNEL = "stream_channel";
public static final String TYPE_GPS_TIMEZONE = "gps_timezone";
public static final String TYPE_SPEED_WARNING = "speed_warning";
public static final String TYPE_PIP_ENABLE = "pip_enable";
public static final String TYPE_BACK_EV = "back_ev";
public static final String TYPE_STAMP_ISO = "stamp_iso";
public static final String TYPE_BONJOUR_DISCOVERY_NAME = "bonjour_discovery_name";
public static final String TYPE_POWER_VOICE = "power_voice";
public static final String TYPE_SOS = "sos";
public static final String TYPE_CHECK_AUTO_RECORD = "check_auto_record";
public static final String TYPE_STAMP_GPS = "stamp_gps";
public static final String TYPE_P2P_ENABLE = "p2p_enable";
public static final String TYPE_P2P_UID = "p2p_uid";
public static final String TYPE_P2P_STATUS = "p2p_status";
public static final String TYPE_P2P_PASSWORD = "p2p_password";
public static final String TYPE_STITCHIMG_MODE = "stitching_mode";
public static final String TYPE_RTSP_TRANSPORT = "rtsp_transport";
public static final String TYPE_P2P_DOMAIN_OTUS = "p2p_domain_otus";
public static final String TYPE_SCREEN_BRIGHTNESS = "screen_brightness";
public static final String TYPE_PUSH_NOTIFICATION = "push_notification";
public static final String TYPE_DEVICE_LOCATION = "device_location";

// Settings Info
public static final String TYPE_STATUS = "status";
public static final String TYPE_CARD_STATUS = "card_status";
public static final String TYPE_VIDEO_FREE = "video_free";
public static final String TYPE_PHOTO_FREE = "photo_free";
public static final String TYPE_CAMERA_FREE = "camera_free";
public static final String TYPE_CAMERA_TOTAL = "camera_total";
public static final String TYPE_BATTERY_LEVEL = "battery_level";
```

<a name="FNConstants-OtusP2PErrorCode"></a>
## 9.7 Otus P2P ErrorCode

``` java
public static final int OTUS_P2P_NOT_INITIALIZED = 0x80000000;
public static final int OTUS_P2P_EXCEED_MAX_SERVICE = 0x80000001;
public static final int OTUS_P2P_BIND_LOCAL_SERVICE = 0x80000002;
public static final int OTUS_P2P_LISTEN_LOCAL_SERVICE = 0x80000003;
public static final int OTUS_P2P_FAIL_CREATE_THREAD = 0x80000004;
public static final int OTUS_P2P_ALREADY_CONNECTED = 0x80000005;
public static final int OTUS_P2P_DISCONNECTED = 0x80000006;
public static final int OTUS_P2P_ALREADY_INITIALIZED = 0x80000007;
public static final int OTUS_P2P_INVALID_SID = 0x80000008;
public static final int OTUS_P2P_UID_UNLICENSE = 0x80000009;
public static final int OTUS_P2P_BIND_UID_NO_PERMISSION = 0x80000010;
public static final int OTUS_P2P_UID_NOT_SUPPORT_RELAY = 0x80000011;
public static final int OTUS_P2P_UID_NOT_SUPPORT_P2P = 0x80000012;
public static final int OTUS_P2P_DEVICE_NOT_ONLINE = 0x80000013;
public static final int OTUS_P2P_DEVICE_NOT_LISTENING = 0x80000014;
public static final int OTUS_P2P_NETWORK_UNREACHABLE = 0x80000015;
public static final int OTUS_P2P_FAILED_SETUP_CONNECTION = 0x80000016;
public static final int OTUS_P2P_LOGIN_FAILED = 0x80000017;
public static final int OTUS_P2P_EXCEED_MAX_SESSION = 0x80000018;
public static final int OTUS_P2P_CLIENT_NOT_SUPPORT = 0x80000019;
public static final int OTUS_P2P_INVALID_ARG = 0x80000020;
public static final int OTUS_P2P_SYSTEM_RESOURCE_LACK = 0x80000021;
public static final int OTUS_P2P_FAIL_RESOLVE_HOSTNAME = 0x80000022;
public static final int OTUS_P2P_FAIL_CREATE_MUTEX = 0x80000023;
public static final int OTUS_P2P_SETCALLBACK_NULL = 0x80000024;
public static final int OTUS_P2P_FAIL_GET_DNSIP = 0x80000025;
public static final int OTUS_P2P_FAIL_STOP_THREAD = 0x80000026;
public static final int OTUS_P2P_SERVICE_PROTOCOL_NOT_SUPPORT = 0x80000027;
public static final int OTUS_P2P_INVALID_PORTMAPPING_INDEX = 0x80000028;
public static final int OTUS_P2P_SDK_INCOMPATIBLE = 0x80000028;
public static final int OTUS_P2P_INVALID_OPTNAME = 0x8000002a;
public static final int OTUS_P2P_INVALID_OPT = 0x8000002b;
public static final int OTUS_P2P_EXPIRED = 0x8000002c;
public static final int OTUS_P2P_NEED_AUTH = 0x10000007;
public static final int OTUS_P2P_AUTH_ERROR = 0x10000008;
```
