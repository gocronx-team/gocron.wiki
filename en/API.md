[English](Home.md) | [中文](../zh-CN/API.md) | [Back to Directory](Home.md)

---

## Parameters and Encryption Method
> Before using the API, please configure api.key and api.secret in the configuration file conf/app.ini  
To disable signature verification, add `api.sign.enable = false` in the configuration file  

| Parameter |  Type  |     Meaning     |               Note               |
|:------:|:------:|:------------:|:--------------------------------:|
|   time   | int |    Unix timestamp (seconds)    | e.g.: 1495519926 |
| sign |   string  | Signature (lowercase) |    e.g.: 418819b148815894e4abfa944d19f70f      |

### Signature Generation Rules
1. Concatenate parameter values into a string (api.key + time + request url path + api.secret)
2. Generate signature with md5  
Example
```php
$apiKey = "absddd"
$time = "1495519926"
$urlPath = "/api/v1/tasklog/update-status"
$apiSecret = "lisixasdse" 
$sign = md5($apiKey . $time . $urlPath . $apiSecret)

```

## Return Value
Format `json`  
Return parameters

|  Parameter |     Type    |     Meaning     |        Note       |
|:-------:|:-----------:|:------------:|:-----------------:|
|   code  |     int     |    Status code    | 0: Success, Non-0: Failure |
| message |    string   | Status description |                   |
|   data  | object, null |   Additional info   |                   |

## System Management APIs

### Get Log Retention Configuration

**Endpoint**: `GET /system/log-retention`

**Request Parameters**: None

**Response Example**:
```json
{
  "code": 0,
  "message": "",
  "data": {
    "days": 30,
    "cleanup_time": "03:00",
    "file_size_limit": 100
  }
}
```

**Response Parameters**:

| Parameter | Type | Description |
|:------:|:----:|:----:|
| days | int | Database log retention days |
| cleanup_time | string | Cleanup time, format HH:MM |
| file_size_limit | int | Log file size limit in MB |

### Update Log Retention Configuration

**Endpoint**: `POST /system/log-retention`

**Request Parameters**:

| Parameter | Type | Required | Description |
|:------:|:----:|:----:|:----:|
| days | int | Yes | Database log retention days, range 0-3650 |
| cleanup_time | string | Yes | Cleanup time, format HH:MM |
| file_size_limit | int | Yes | Log file size limit in MB, range 0-10240 |

**Request Example**:
```json
{
  "days": 30,
  "cleanup_time": "03:00",
  "file_size_limit": 100
}
```

**Response Example**:
```json
{
  "code": 0,
  "message": "Save successful",
  "data": null
}
```