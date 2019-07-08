### Start Sileno+ mower for 2 hours

| Datapoint | Value | Unit | Comment |
| --------- | ----- | :--: | ------- |
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.mower.command.start_override_timer.parameters.duration | 7200 | s |  set duration |
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.mower.command.start_override_timer.trigger | true | | send command

### Open valve 2 of smart Irrigation Control for 45 minutes
| Datapoint | Value | Unit | Comment |
| --------- | ----- | :--: | ------- |
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.\<id1\>.\<id2\>.properties.duration | 45| Query: min, Answer: s | set duration
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.\<id1\>.\<id2\>.properties.state| manual |  | operation mode
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.\<id1\>.\<id2\>.properties.valve_id| 2 | | valve number
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.\<id1\>.\<id2\>.smart_trigger | true | | send command to the cloud

### Irrigate with smart Water Control for 20 minutes
#### Start irrigation
| Datapoint | Value | Unit | Comment |
| --------- | ----- | :--: | ------- |
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.outlet.command.manual_override.parameters.duration | 20| Query: min, Answer: s? | set duration
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.outlet.command.manual_override.trigger | true | | send command to the cloud

#### Stop running irrigation
| Datapoint | Value | Unit | Comment |
| --------- | ----- | :--: | ------- |
| gardena.0.datapoints.\<garden-id\>.\<device-id\>.abilities.outlet.command.cancel_override.trigger | true | | send command to the cloud