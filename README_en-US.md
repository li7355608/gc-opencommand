# gc-opencommand-plugin

[中文](README.md) | English

A plugin that opens the GC command execution interface for third-party clients

Since `1.7.0`, multiple commands can be separated by `|` or newline, for example:
```shell
/a 1 | /a 2
/a 3
```

Invoking `ping` the response data will contain the plugin version.

This repository is a fork of the original `gc-opencommand-plugin`. It keeps the `/opencommand/api` endpoints, Socket protocol, and `config.json` fields compatible. The main differences are listed below.

## Differences from the original

### Server compatibility

- Adapted to AstaPS / Grasscutter `7.2.0` routing API: `applyRoutes` in `OpenCommandHandler` and `OpenCommandOnlyHttpHandler` now takes `RoutesConfig` instead of `Javalin`.
- Compilation target upgraded to Java 21, and Gradle Wrapper upgraded to `9.9.3`.

### Request handling

- `/opencommand/api` now validates null request bodies and null `action`, returning `400 Invalid request` for invalid requests.
- Console command execution now clears `consoleMessageHandler` in a `finally` block, so the result collector is released even when a command throws an exception.

### Build and packaging

- The server dependency is now `compileOnly`, so server classes are no longer bundled into the plugin jar.
- The server jar can be located via `-PgrasscutterJar=...`, `grasscutterJar` in `gradle.properties`, or auto-scanning for `grasscutter*.jar` inside the project; a clear error is raised if it is missing.
- The jar task still produces `opencommand-<version>.jar` in the project root.

## Applications using this plug-in
- GrasscutterTools —— Windows Client Tools
- JGrasscutterCommand —— Mirai Plugin, run commands in QQ
- Yunzai-GrasscutterCommand —— Yunzai-bot plugin, execute commands in QQ
- More...

## Server installation

1. Download the `jar` from the Releases page
2. Put it in the `grasscutter/plugins` folder
3. Restart `grasscutter` server

## Player

1. Fill in the service address in the Tool to check plugin status
2. Fill in the UID and send the verification code
3. Fill in the **4-digit integer verification code** received in the game into the Tool verification
4. Enjoy the convenience!

## Console connection

1. When starting for the first time, a `opencommand-plugin` directory will be generated under the `plugins` directory,
   open and edit `config.json`
2. Set the value of `consoleToken` to your connection key. It is recommended to use a long random string of at least 32
   characters. (automatically generated when empty is detected)
3. Restart the server to take effect
4. Select the console identity in the client, and fill in your `consoleToken` to run the command as the console identity

---

## Client request

1. `ping` to confirm whether the `opencommand` plugin is supported
2. `sendCode` sends a verification code to the specified player (re-send is not allowed within 1 minute), and save the
   returned `token`
3. Send `verify` check using `token` and **4-digit integer verification code**
4. If the verification is passed, you can use the `token` to execute the `command` action

## Build

Requirements: JDK 21.

1. Clone this repository
2. Put the server jar (for example `grasscutter-7.2.0.jar`) inside the project directory, configure `grasscutterJar` in `gradle.properties`, or pass `-PgrasscutterJar=...` when building
3. Run `.\gradlew.bat jar` (or `./gradlew jar` on Linux/macOS)
4. The output jar is `opencommand-<version>.jar` in the project root

## Multi server
### Master server (Dispatch)
1. Open `config.json` in the `opencommand-plugin` directory
2. Modify the `socketPort` value to an unused port
3. Set `sockettoken` multi server communication key. It is recommended to use a long random string of at least 32 characters.
4. Restart the server to make the configuration effective

### Sub server (Game)
1. Open `config.json` in the `opencommand-plugin` directory
2. Modify the `sockethost` and `socketport` values to the address and port of the primary server
3. Set the same value of `sockettoken` and the primary server
4. Set the `socketDisplayName` value to your server name (See below for usage [Jump](#get-mulit-server-list))
5. Restart the server to make the configuration effective

---

## `config.json`

```json5
{
   // console connection token (automatically generated when empty is detected)
  "consoleToken": "",
   // Verification code expiration time (seconds)
  "codeExpirationTime_S": 60,
   // Temporary token expiration time (seconds)
  "tempTokenExpirationTime_S": 300,
  // Authorization token last used expiration time (hours)
  "tokenLastUseExpirationTime_H": 48,
   // Multi-server communication port
   "socketPort": 5746,
   // Multi-server communication key
   "socketToken": "",
   // Multi-server Dispatch server address
   "socketHost": "127.0.0.1",
   // multi-server display name
   "socketDisplayName": ""
}
```

## API `/opencommand/api`

Example

```
https://127.0.0.1/opencommand/api
```

## Request

```java
public final class JsonRequest {
    public String token = "";
    public String action = "";
    public Seting server = "";
    public Object data = null;
}
```

## Response

```java
public final class JsonResponse {
    public int retcode = 200;
    public String message = "Success";
    public Object data;
}
```

### Actions

#### `Test connect`

##### Request

| Request | Request data | type     |
|---------|--------------|----------|
| action  | `ping`       | `String` |

##### Response

| Response | Response data | type     |
|----------|---------------|----------|
| retcode  | `200`         | `String` |
| message  | `Success`     | `String` |
| data     | `null`        | `null`   |

#### `Get online players`

##### Request

| Request | Request data | type     |
|---------|--------------|----------|
| action  | `online`     | `String` |

##### Response

| Response | Response data                   | type         |
|----------|---------------------------------|--------------|
| retcode  | `200`                           | `String`     |
| message  | `Success`                       | `String`     |
| data     | `{"count": 0, playerList": []}` | `JsonObject` |

#### `Send code`

##### Request

| Request | Request data | type     |
|---------|--------------|----------|
| action  | `sendCode`   | `String` |
| data    | `uid`        | `Int`    |

##### Response

| Response | Response data | type     |
|----------|---------------|----------|
| retcode  | `200`         | `String` |
| message  | `Success`     | `String` |
| data     | `token`       | `String` |

#### `Verify code`

##### Request

| Request | Request data | type     |
|---------|--------------|----------|
| action  | `verify`     | `String` |
| token   | `token`      | `String` |
| data    | `code`       | `Int`    |

##### Response

Success

| Response | Response data | type     |
|----------|---------------|----------|
| retcode  | `200`         | `String` |
| message  | `Success`     | `String` |
| data     | `null`        | `null`   |

Failed

| Response | Response data         | type     |
|----------|-----------------------|----------|
| retcode  | `400`                 | `String` |
| message  | `Verification failed` | `String` |
| data     | `null`                | `null`   |

#### `Run command`

##### Request

| Request | Request data | type     |
|---------|--------------|----------|
| action  | `command`    | `String` |
| token   | `token`      | `String` |
| data    | `command`    | `String` |

##### Response

Success

| Response | Response data    | type     |
|----------|------------------|----------|
| retcode  | `200`            | `String` |
| message  | `Success`        | `String` |
| data     | `Command return` | `String` |

### Run console command

#### `Get run mode`

##### Request

| Request | Request data | Type     |
|---------|--------------|----------|
| action  | `runmode`    | `String` |
| token   | `token`      | `String` |

##### Response

Success

| Request | Response data                          | Type     |
|---------|----------------------------------------|----------|
| retcode | `200`                                  | `Int`    |
| message | `Success`                              | `String` |
| data    | `1 (Multi server) / 0 (Single server)` | `Int`    |

#### `Get mulit server list`

##### Request

| Request | Request data | Type     |
|---------|--------------|----------|
| action  | `server`     | `String` |
| token   | `token`      | `String` |

##### Response

Success

| Request | Response data | Type         |
|---------|---------------|--------------|
| retcode | `200`         | `Int`        |
| message | `Success`     | `String`     |
| data    | `{}`          | `JsonObject` |

```json5
{
  "retcode": 200,
  "message": "success",
  "data": {
    // Server UUID
    "13d82d0d-c7d9-47dd-830c-76588006ef6e": "2.8.0 Server",
    "e6b83224-a761-4023-be57-e054c5bb823a": "2.8.0 Dev server"
  }
}
```

#### `Run command`

##### Request

> If it is a single server, there is no need to fill in server UUID.

| Request | Request data | Type     |
|---------|--------------|----------|
| action  | `command`    | `String` |
| token   | `token`      | `String` |
| server  | `UUID`       | `String` |
| data    | `command`    | `String` |

##### Response

Success

| Request | Response data    | Type     |
|---------|------------------|----------|
| retcode | `200`            | `Int`    |
| message | `Success`        | `String` |
| data    | `Command return` | `String` |
