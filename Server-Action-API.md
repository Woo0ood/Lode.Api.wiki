# JSONAPI-Nukkit (X) HTTP API 文档
# **Server Action**

API 文档描述

Version 20190823.01

# APIs

> `POST` /api/Server/GetServerInfo

## 获取服务器信息

- Request

    NO

- Response

| Response Code | Reason | Response Model |
| -- | -- | -- |
| 200 | successful operation | [ServerInfo](#ServerInfo) |
    
---

> `POST` /api/Server/ExecuteCommand

## 执行 Console Command

- Request

    | Name | Location in | Schema |
    | -- | -- | -- |
    | Data | query | [ExecuteCommandParam](#ExecuteCommandParam) |

- Response

    | Response Code | Reason | Response Model |
    | -- | -- | -- |
    | 200 | successful operation | boolean |

---

> `POST` /api/Server/SetMaxPlayer

## 临时设置允许的最大玩家数量

- Request

    | Name | Location in | Schema |
    | -- | -- | -- |
    | Data | query | [SetMaxPlayerParam](#SetMaxPlayerParam) |

- Response

    | Response Code | Reason | Response Model |
    | -- | -- | -- |
    | 200 | successful operation | / |

---

> `POST` /api/Server/SetAutoSave

## 设置服务器是否开启自动保存

- Request

    | Name | Location in | Schema |
    | -- | -- | -- |
    | Data | query | [SetAutoSaveParam](#SetAutoSaveParam) |

- Response

    | Response Code | Reason | Response Model |
    | -- | -- | -- |
    | 200 | successful operation | / |

---

> `POST` /api/Server/SendBroadcastMessage

## 发送 Broadcast Message

- Request

    | Name | Location in | Schema |
    | -- | -- | -- |
    | Data | query | [SendBroadcastMessageParam](#SendBroadcastMessageParam) |

- Response

    | Response Code | Reason | Response Model |
    | -- | -- | -- |
    | 200 | successful operation | int |

---

> `POST` /api/Server/SetServerProps

## 修改服务器配置文件（server.properties）

- Request

    | Name | Location in | Schema |
    | -- | -- | -- |
    | Data | query | [SetServerPropsParam](#SetServerPropsParam) |

- Response

    | Response Code | Reason | Response Model |
    | -- | -- | -- |
    | 200 | successful operation | boolean |

---

# 实体定义

## SetServerPropsParam

| name | type | description | example |
| -- | -- | -- | -- |
| key | string | 修改项的 key | example msg. |
| value | string | 修改项的 value | example msg. |

```javascript
{
    "key": "motd"，
    "value": "一个神奇的服务器."
}
````

---

## SendBroadcastMessageParam

| name | type | description | example |
| -- | -- | -- | -- |
| message | string | 要发送的 Broadcast Message | example msg. |

```javascript
{
    "message": "example msg."
}
````

---

## SetAutoSaveParam

| name | type | description | example |
| -- | -- | -- | -- |
| isAutoSave | boolean | 是否自动保存 | true |

```javascript
{
    "isAutoSave": true
}
````

---

## SetMaxPlayerParam

| name | type | description | example |
| -- | -- | -- | -- |
| maxPlayer | int | 最大玩家值 | 256 |

```javascript
{
    "maxPlayer": 256
}
````

---

## ExecuteCommandParam

| name | type | description | example |
| -- | -- | -- | -- |
| command | string | 需要执行的命令 | say Hello World! |

```javascript
{
    "command": "say Hello World!"
}
````

---

## ServerInfo

服务器信息

| name | type | description | example |
| -- | -- | -- | -- |
| port | int | Nukkit 的游戏端口 | 19132 |
| version | string | Nukkit 的游戏版本号 | v1.12.0 |
| onlinePlayerCount | int | 当前在线玩家数量 | 0 |
| ip | string | int | Nukkit 绑定的 IP 地址 | 0.0.0.0 |
| maxPlayerCount | int | 当前设定的最大玩家数量 | 20 |
| motd | string | Nukkit-Server 的 motd | 一个 MCPE 服务器 |
| subMotd | string | Nukkit-Server 的 sub-motd | 由 Nukkit 强力驱动| 
| nukkitVersion | string | Nukkit 的编译版本号 | git-d21dd2f |
| apiVersion | string | Nukkit 的 API Version | 1.0.8 |
| gameMode | int | 当前的游戏模式 | 0 |
| difficulty | int | 当前的游戏难度 | 1 |
| pluginCount | int | 当前已安装的插件数量 | 5 |
| isAutoSave | boolean | 当前是否启用自动保存功能 | true |

```javascript
{
    "port": 19132,
    "version": "v1.12.0",
    "onlinePlayerCount": 0,
    "ip": "0.0.0.0",
    "maxPlayerCount": 20,
    "motd": "test 2222",
    "subMotd": "https://nukkitx.com",
    "nukkitVersion": "git-d21dd2f",
    "apiVersion": "1.0.8",
    "gameMode": 0,
    "difficulty": 1,
    "pluginCount": 1,
    "isAutoSave": true
}
````