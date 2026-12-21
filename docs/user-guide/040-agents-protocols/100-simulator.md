# Simulator

Simulate a connection to an external service, useful during development when the real service is un-available etc. It can also be used to replay a fixed set of simulated values, once by default or repeatedly with a custom schedule.

## Agent configuration
There is no configuration required on the agent for this protocol.


## Agent link
For attributes linked to this agent, the following describes the supported agent link fields which are in addition to the standard [Agent Link](./010-overview.md#agent-links) fields:

| Field | Description | Value type | Required |
| ------------- | ------------- | ------------- | ------------- |
| `replayData` | A dataset of values that should be replayed (i.e. written to the linked attribute) according to the `schedule` | [SimulatorReplayDatapoint[]](https://github.com/openremote/core/blob/main/model/src/main/java/org/openremote/model/simulator/SimulatorReplayDatapoint.java) | N |
| `schedule` | When and how often the dataset is replayed. Defaults to once, from the start of the current day in UTC until the last value. | [SimulatorProtocol.Schedule](https://github.com/openremote/core/blob/main/agent/src/main/java/org/openremote/agent/protocol/simulator/SimulatorProtocol.java) | N |
| `timezone` | The timezone the Simulator should follow when replaying the dataset. | [TimeZone](https://github.com/openremote/core/blob/main/agent/src/main/java/org/openremote/agent/protocol/simulator/SimulatorAgentLink.java) | N |

## Additional info
Attributes linked to this agent that are written to will follow a route through the system as if it came from a remote service.

The `has predicted data points` configuration item will cause the dataset of the current and next occurrence to be inserted as predicted data points alongside the normally scheduled data points.

![](img/simulator-chart.png)

If the `replayData` contains data points scheduled after the end of the `schedule`, the data points will be ignored.

### Simulator Replay Datapoints
Attributes linked to this agent that have a `replayData` field in their Agent Link will cause the values within to be replayed according to the schedule. Each `SimulatorReplayDatapoint` value must have a `timestamp` (seconds after the start of the occurrence) and a `value`, this value will then be written to the attribute at that time.

### Schedule
The schedule can be set to occur only once by selecting "Plan an occurrence". This will allow a period to be specified where the data will be replayed. Any datapoints specified to be replayed after the end date are ignored.

![](img/simulator-scheduler-occurr.png)

The dataset can also be replayed recurringly by selecting "Plan a repeating occurrence". In addition to the period options this allows a frequency to be specified and how the repeating occurrence ends.

The `frequency` defines how often the replay data is replayed. The frequency can be set to replay the dataset every `minute`, `hour`, `day`, `week`, `month` or `year`. By increasing the number alongside the selected frequency (the `interval`),  the frequency will change to run every few `minutes`, `hours`, `days`, `weeks`, `months` or `years`. Besides the interval and frequency, the dataset can also be replayed on certain days of the week when selected.

The `repeating occurrence ending` can be specified to stop at a certain date and time or set to end after a certain amount of occurrences.

These options follow the [RFC 5545 RRULE](https://datatracker.ietf.org/doc/html/rfc5545#section-3.3.10) specification.

![](img/simulator-scheduler-recurr.png)

If the schedule is not provided it defaults to the start of the current day and replays the dataset once.

### Timezone
The timezone parameter allows the replay data to follow any specified timezone. Upon adding a new SimulatorAgentLink the timezone parameter will be added with the users' timezone. If not specified will fall back to UTC.
