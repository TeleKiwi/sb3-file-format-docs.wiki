This page will contain information about stage monitors.

## monitors
Type: object[]

A list containing information about stage monitors. All the objects are unnamed.

### monitors.[unnamed object]
Type: object

A object representation of a stage monitor.

#### id
Type: string

A randomly generated ID for the monitor.

#### mode
Type: string

Is the mode the monitor displays in. Can either be "default", "large" or "slider". Defaults to "default".

#### opcode
Type: string

Is the opcode of the block, as referenced in the Scratch VM. Is in the format CATEGORY_(BLOCK_NAME). 

#### params
Type: object

Contains information about a monitor's contents. Only used for variables; is an empty object for other types of monitors.

The only field is "VARIABLE" or "LIST", and is a reference to the variable or list, as defined in the "blocks" object.

#### spriteName
Type: string | null

A reference to the sprite the monitor belongs to. If the monitor is global (e.g global variables), this field is null.

#### value
Type: number

The value the monitor reports.

#### width
Type: number

Currently unknown: may have been a scrapped feature. Only present on variable/list monitors, and defaults to 0.

#### height
Type: number

Currently unknown: may have been a scrapped feature. Only present on variable/list monitors, and defaults to 0.

#### x
Type: number

The x position of the monitor, where 0 is the far left of the Stage.

#### y
Type: number

The y position of the monitor, where 0 is the top of the Stage.

#### visible
Type: boolean

Reports if the monitor is currently visible on the Stage.

#### sliderMin
Type: number

For slider monitors. The smallest number the slider can go to. Defaults to 0.

#### sliderMax
Type: number

For slider monitors. The largest number the slider can go to. Defaults to 100.

#### isDiscrete
Type: boolean

Currently unknown. Defaults to true.
