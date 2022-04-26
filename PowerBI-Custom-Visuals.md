# Structure of a Custom Visual

## Input Data & Settings

The first step of the custom visual is defining the types of data that can be loaded, and the various settings that will be available. This is handled by the `capabilities.json` file in the root of the directory. The content of this file controls the display of the input data pane and the visualisation settings pane in PowerBI.

There are three primary components of the `capabilities.json` file:
  - `dataRoles`
  - `objects`
  - `dataViewMappings`

### `dataRoles`

The `dataRoles` section is used to specify the input data fields that will be displayed in PowerBI, and whether a given input will define the groupings when aggregrating the other inputs.
