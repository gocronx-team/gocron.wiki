[English](../en/API.md) | [中文](Home.md) | [返回目录](Home.md)

---

## 参数及加密方法
> 使用API前请在配置文件conf/app.ini中配置 api.key, api.secret  
关闭签名验证, 在配置文件中添加 `api.sign.enable = false`  

| 参数名 |  类型  |     含义     |               备注               |
|:------:|:------:|:------------:|:--------------------------------:|
|   time   | int |    Unix时间戳(秒)    | 例: 1495519926 |
| sign |   string  | 签名(小写) |    例: 418819b148815894e4abfa944d19f70f      |

### 签名生成规则
1. 参数值拼接成字符串, (api.key + time + 请求url路径 + api.secret)
2. md5生成签名  
例
```php
$apiKey = "absddd"
$time = "1495519926"
$urlPath = "/api/v1/tasklog/update-status"
$apiSecret = "lisixasdse" 
$sign = md5($apiKey . $time . $urlPath . $apiSecret)

```

## 返回值
格式 `json`  
返回参数

|  参数名 |     类型    |     含义     |        备注       |
|:-------:|:-----------:|:------------:|:-----------------:|
|   code  |     int     |    状态码    | 0: 成功 非0: 失败 |
| message |    string   | 状态描述信息 |                   |
|   data  | object, null |   附加信息   |                   |

## 系统管理接口

### 获取日志保留配置

**接口地址**：`GET /system/log-retention`

**请求参数**：无

**返回示例**：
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

**返回参数说明**：

| 参数名 | 类型 | 说明 |
|:------:|:----:|:----:|
| days | int | 数据库日志保留天数 |
| cleanup_time | string | 清理时间，格式 HH:MM |
| file_size_limit | int | 日志文件大小限制，单位MB |

### 更新日志保留配置

**接口地址**：`POST /system/log-retention`

**请求参数**：

| 参数名 | 类型 | 必填 | 说明 |
|:------:|:----:|:----:|:----:|
| days | int | 是 | 数据库日志保留天数，范围 0-3650 |
| cleanup_time | string | 是 | 清理时间，格式 HH:MM |
| file_size_limit | int | 是 | 日志文件大小限制，单位MB，范围 0-10240 |

**请求示例**：
```json
{
  "days": 30,
  "cleanup_time": "03:00",
  "file_size_limit": 100
}
```

**返回示例**：
```json
{
  "code": 0,
  "message": "保存成功",
  "data": null
}
```
  