### Introduction

This document is prepared using Sunbird Telemetry Design Specification.

### Telemetry Event Types

* Start, End
* Interact
* Impression
* Audit


### Telemetry Event Structure 

All events follow a common data structure, though the event data structure (“edata”) differs for each event. The complete data structure is as follows:

```json

{
  "eid": "Required: Event_type",
  "ets": "Required: Epoch timestamp of event",
  "ver": "Required: Version of the event data structure",
  "mid": "Required: Unique message ID",
  "actor": {
    "id": "Required: id of the actor",
    "type": "Required: User, System etc"
  },
  "context": {
    "pdata": { //optional
      "id": "Required: unique id assigned to that component which produced the data",
      "ver": "Optional: version of the build"
    },
    "env": "Required: which env create the event",
    "sid": "Required: session id"
  },
  "object": { // optional
    "id": "Required. Id of the object",
    "type": " Required. Type of the object. Example - Dataset, MasterDataset, Metric etc",
    "ver": "Optional. version of the object Ex - 1.0.0"
  },
  "edata": {}
}

```

**Note**:

All events have the same structure with only difference in edata structures.
All events have unique event codes i.e., (IDs).

### Impression

```json
{
  "edata": {
    "type": "Required. Impression type (list, detail, view, edit, workflow, search)",
    "subtype": "Optional. Additional subtype. 'Paginate', 'Scroll'",
    "pageid": "Required: Unique page id",
    "uri": "Required. Relative URL of the content"
  }
}
```

### Interact

```json
{
  "edata": {
    "id": "Required. Resource (button, screen, page, etc) id on which the interaction happened",
    "type": "Required. Type of interaction CLICK, TOUCH,DRAG,DROP,PINCH"
  }
}

```

### Audit

```json
{
  "edata": {
    "action": "Required, Example - add_transformation",
    "state": "Optional: Current State",
    "props": [
      {
        "property": "",
        "ov": "",
        "nv": ""
      }
    ],
    "transition": {
      "fromState": "",
      "toState": "",
      "timeUnit": "",
      "duration": ""
    }
  }
}
```

### Session Start, End

```json
{
  "edata": {
    "type": "Required. app, session",
    "duration": "Optional. Time taken to initialize/start",
    "pageid": "Optional. Page/Stage id where the start/end has happened."
  }
}

```

### Actions Examples

* Dataset (create, add transformation) -> dataset_create_add_transformation
* Dataset (edit, delete transformation) -> dataset_edit_delete_transformation

### Page ID Example

```json
{
  "home": {
    "home": "home"
  },
  "metrics": {
    "infra": "metrics:infra",
    "api": "metrics:api",
    "ingestion": "metrics:ingestion",
    "processing": "metrics:processing",
    "storage": "metrics:storage"
  },
  "dataset": {
    "create": "dataset:create",
    "edit": "dataset:edit"
  },
  "masterDataset": {
    "create": "masterDataset:create",
    "edit": "masterDataset:edit"
  }
}
```


