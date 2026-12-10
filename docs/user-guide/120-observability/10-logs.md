# Logs

The manager uses Java Util Logging (JUL) and writes log messages to the following places:

- **Console**: the output that `docker logs` shows.
  The console handler logs at INFO and above by default.
- **Log file**: `openremote.log` in the directory set by `OR_LOGGING_DIR`, or the `logs` directory in `OR_STORAGE_DIR` when `OR_LOGGING_DIR` is not set.
  The file handler logs all levels and rotates over 30 files of 10 MB each.
- **Syslog events**: the events on the Logs page of the Manager UI.
  They have their own level settings and a log level override doesn't change them.

The logger levels come from a `logging.properties` file.
To use a custom file, set `OR_LOGGING_CONFIG_FILE`, as described in [Manager endpoints and file paths](../../architecture/20-manager-endpoints-and-file-paths.md).
The [built-in configuration](https://github.com/openremote/core/blob/main/manager/src/main/resources/logging.properties) sets these OpenRemote levels:

```properties
.level=INFO
org.openremote.level=INFO
org.openremote.manager.mqtt.level=FINE
org.openremote.manager.event.ClientEventService.level=FINE
```

## Change log levels at runtime

A super user can override logger levels on a running manager without a restart.
Use this to debug a problem for a limited time, for example to log what the rules engines do.
Every override has an end time, after which the levels from `logging.properties` apply again.

### Prerequisites

You are logged in as a super user: a user in the `master` realm with the `Super admin` realm role.
Other users don't see the **Log levels** menu item.

### Set log levels

1. Open the ⋮ menu and choose **Log levels**.
2. Choose **Set log levels**.
3. For each logger, add a row, then choose or type the logger name and choose a level.
   **Root (all loggers)** is the root logger.
4. Set **Ends**.
   It defaults to 30 minutes from now and must be in the future.
5. Choose **Apply**.
   For FINER and FINEST, the manager first asks you to confirm with **Apply anyway**, because these levels log every attribute event and rules fact change, including their values.

![Set log levels dialog with org.openremote.manager.rules and org.openremote.rules.RulesEngineStats set to FINE and an end time 30 minutes from now](img/log-levels-dialog.png)
_Figure 1. The Set log levels dialog._

The page shows the override as **Active**, with the loggers and levels, the end time and the time left.

![Active log level override that sets org.openremote.manager.rules and org.openremote.rules.RulesEngineStats to FINE, with its end time and time left](img/log-levels-override.png)
_Figure 2. An active log level override._

### How an override behaves

- The levels apply immediately.
  They revert at the end time, when you choose **End now** and when the manager restarts.
  The manager doesn't store an override.
- **Change levels** replaces the active override, including its end time.
- The available levels are SEVERE, WARNING, INFO, FINE, FINER and FINEST.
- While an override is active, the console logs at least the lowest level in the override.
  Loggers that `logging.properties` already sets to FINE, such as `org.openremote.manager.mqtt` and `org.openremote.manager.event.ClientEventService`, then print to the console as well.
  An override never raises the console level.
- The periodic rules engine statistics on `org.openremote.rules.RulesEngineStats` follow an override, so you can turn them on and off without a restart.

:::note

As in `logging.properties`, the most specific logger with a level wins.
A **Root (all loggers)** entry doesn't change the `org.openremote.*` loggers, because `logging.properties` sets a level for `org.openremote`.
To change the output of OpenRemote code, add `org.openremote` or a package below it.

:::

### Useful loggers

The **Set log levels** dialog suggests these loggers:

| Logger                                  | Covers                                          |
| --------------------------------------- | ----------------------------------------------- |
| `org.openremote`                        | All OpenRemote code without a level of its own  |
| `org.openremote.manager.rules`          | Rules engines and rulesets                      |
| `org.openremote.rules.RulesEngineStats` | Periodic rules engine statistics                |
| `org.openremote.agent.protocol`         | Agents and protocols                            |
| `org.openremote.manager.mqtt`           | MQTT broker                                     |
| `org.openremote.manager.gateway`        | Edge gateway connections and gateway tunnels    |
| `org.openremote.manager.asset`          | Asset processing, storage and attribute linking |

### REST API

The override is also available through the REST API at `/api/{realm}/logging/override`.
All operations require a super user and return `403 Forbidden` for other users.

| Method   | Description                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------ |
| `GET`    | Returns the active override, or `204 No Content` when none is active.                                  |
| `PUT`    | Applies an override and replaces any active one. Returns `400 Bad Request` if the end time has passed. |
| `DELETE` | Ends the active override and restores the previous levels.                                             |

The `PUT` body maps logger names to levels and sets the end time.
An empty logger name is the root logger.
The `endTime` field takes milliseconds since the Unix epoch or an ISO 8601 date-time string, and `GET` returns it in milliseconds.

```json
{
  "levels": { "org.openremote.manager.rules": "FINEST" },
  "endTime": 1797000000000
}
```

## View the log output

While an override is active, the **Log levels** page also shows the records that its loggers write, in the **Log output** section.
Use it when you can't read the console or the log file, for example on a deployment without shell access.
Otherwise, `docker logs` and `openremote.log` contain the same records, together with the output of all other loggers.

The section shows the newest records first and updates every 3 seconds.
Until a logger writes a record, it shows **Waiting for log records**.
Each row shows the **Time** with milliseconds, the **Level**, the **Logger** and the **Message**, including the stack trace if the record has one.
Hover over the time to see the full date.

![Log output section of an active override that sets org.openremote.container.web.LoggingFilter to FINER, with the Limit selector and FINE records of HTTP requests](img/log-levels-output.png)
_Figure 2. The log output of an active log level override._

### Which records appear

A record appears when the nearest logger with a level, starting at the record's own logger, is one of the loggers in the override.
This is the logger whose level decided that the record was logged.
For the reason in the [note above](#how-an-override-behaves), a **Root (all loggers)** entry therefore doesn't show records from `org.openremote.*` loggers.
Records from other loggers don't appear, even when they print to the console while the override is active.

### Limits

- The manager keeps the last 5000 records in memory, on that manager only.
  It clears them when the override ends or when **Change levels** replaces it.
- **Limit** sets how many rows the section shows: 25, 50 (the default), 100 or 200.
- **Some records were dropped** means that more records arrived between two updates than the limit shows.
  Raise the limit or set fewer loggers.

:::tip

To try the log output, set `org.openremote.container.web.LoggingFilter` to FINER and confirm with **Apply anyway**.
The manager then logs every HTTP request with its path, status and duration, including the requests the page makes every 3 seconds to update the log output.

:::

### Log output REST API

The records are also available through the REST API.
The operation requires a super user and returns `403 Forbidden` for other users.

```text
GET /api/{realm}/logging/override/output?after=<sequence>&limit=<limit>
```

| Parameter | Description                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| `after`   | Returns only records with a higher sequence number. Defaults to `0`.                                         |
| `limit`   | Maximum number of records to return, from 1 to 200. Defaults to `50`. Other values return `400 Bad Request`. |

The response contains the newest records after `after`, oldest first.
`dropped` is `true` when records after `after` are missing, because the limit cut them off or the manager no longer keeps them.
To poll, pass the highest `sequence` you received as `after` in the next request.
Sequence numbers keep increasing across overrides until the manager restarts.
When there are no records, for example when no override is active, the response leaves out `records` and only contains `dropped`.

```json
{
  "records": [
    {
      "sequence": 2,
      "timestamp": 1796904801859,
      "level": "FINE",
      "logger": "org.openremote.container.web.LoggingFilter.API",
      "thread": "WebService task-2",
      "message": "HTTP request={method=GET, path=/api/realm, ...}, response={tookMillis=9, status=200, ...}"
    }
  ],
  "dropped": false
}
```
