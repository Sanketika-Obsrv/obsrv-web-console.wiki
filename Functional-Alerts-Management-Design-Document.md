# Introduction

The purpose of this design document is to outline the specifications and requirements for developing a CRUD API to manage custom functional alerts. The API will be designed to work with various alerting managers such as Grafana Alerting Manager and Prometheus Alerting Manager, with the ability to extend it to other alerting managers in the future.

The API will also persist alert metadata in a database table and provide additional functionality to take actions on alerts.

## Goals and Objectives:
- Alert Creation: Provide an interface to create new alerts.
- Design should be extensible to support various alerting managers such as Grafana or prometheus.
- Alert Configuration Management: Allow users to manage existing alerts.Update metadata for a alert rule or delete an alert rule etc.
- Life-cyle management of an alert - Draft -> Live -> Retired
- Alert Silencing: Provide the ability to silence alerts temporarily to suppress notifications during known events or maintenance activities.
- Alert Visualisation: Provide a dashboard or visualisation interface to view and monitor the status of alerts in real-time.
- Actions on alerts - Add Action Handler on each alert. Example increase node when disk usage is too high.
- Notification Channels: Support multiple notification channels (e.g., web-console, email, SMS). Web-console is by default enabled.
- Query Builder and Visualization capability to end user to ease the flow of alert creation.
- Alert Escalation which requires immediate attention.

## Table Schema Design

```

CREATE TABLE "public"."alerts" (
    "id" varchar NOT NULL,
    "manager" varchar,
    "name" varchar,
    "status" varchar,
    "description" varchar,
    "expression" varchar,
    "severity" varchar,
    "category" varchar,
    "annotations" json DEFAULT '{}'::json,
    "labels" json DEFAULT '{}'::json,
    "frequency" varchar DEFAULT '1m'::character varying,
    "interval" varchar DEFAULT '1m'::character varying,
    "metadata" json DEFAULT '{}'::json,
    "created_by" varchar DEFAULT 'SYSTEM'::character varying,
    "updated_by" varchar DEFAULT 'SYSTEM'::character varying,
    "createdAt" timestamptz NOT NULL,
    "updatedAt" timestamptz NOT NULL,
    "context" json DEFAULT '{}'::json,
    "notification" json DEFAULT '{}'::json,
    PRIMARY KEY ("id")
);

CREATE TABLE "public"."notificationChannel" (
    "id" varchar NOT NULL,
    "manager" varchar,
    "name" varchar,
    "status" varchar,
    "type" varchar,
    "config" json DEFAULT '{}'::json,
    "created_by" varchar DEFAULT 'SYSTEM'::character varying,
    "updated_by" varchar DEFAULT 'SYSTEM'::character varying,
    "createdAt" timestamptz NOT NULL,
    "updatedAt" timestamptz NOT NULL,
    "context" json DEFAULT '{}'::json
    PRIMARY KEY ("id")
);


CREATE TABLE "public"."silences" (
    "id" text NOT NULL,
    "manager" text NOT NULL,
    "alert_id" text NOT NULL,
    "created_by" text NOT NULL,
    "updated_by" text NOT NULL,
    "start_time" timestamptz NOT NULL,
    "end_time" timestamptz NOT NULL,
    "context" json,
    "createdAt" timestamptz NOT NULL,
    "updatedAt" timestamptz NOT NULL,
    PRIMARY KEY ("id")
);


CREATE TABLE IF NOT EXISTS "metrics" (
    "id" varchar NOT NULL,
    "alias" varchar UNIQUE,
    "component" varchar,
    "metric" varchar,
    "context" json DEFAULT '{}'::json,
    "createdAt" timestamptz NOT NULL,
    "updatedAt" timestamptz NOT NULL,
    PRIMARY KEY ("id")
);


```

Columns Description

- Alerts table:
	- Columns:
		- id: Unique identifier for the alert.
		- manager: Name of the alerting manager used. Enum (prometheus, grafana etc)
		- name: Name of the alert.
		- status: current state of the alert rule (draft, live, retired etc)
		- description: Description of the alert.
		- expression: Conditional Expression for the alert rule.
		- category:  (Infrastructure, API, Ingestion, Processing etc)
		- severity: Severity level of the alert. Enum(critical, warning etc)
		- labels: Labels if Any.
		- annotations : Annotations if any.
		- frequency: How frequently to evaluate this rule (Ex - 1m, 1d etc).
		- interval: Once the alerting condition is breached. It should persist for this interval to fire an alert.
		- metadata:. Optional metadata payload supported by underlying alerting manager.
		- notification: channel details associated with the rule. 
		- context: option context to be passed like datasetID, scope etc.
- Silence Rules table:
	- Columns:
		- manager: Name of the alerting manager used. Enum (prometheus, grafana etc)
		- alertId : alert rule identifier to apply the silencing
		- startTime: Start date and time of the silence rule.
		- endTime: End date and time of the silence rule.
		- context: Optional context info to be passed.
- Notification Table
	- Columns
		- manager(String): Name of the alerting manager used. Enum (prometheus, grafana etc)
		- name: name of the unique notification channel
		- type: type of channel - slack, teams, email etc
		- status: current state of the channel (draft, live, retired etc)
		- config: config object based on the channel type
		- context: optional context object to be passed along with the channel
- Metrics Alias Table <To be used within the query builder>
	- Columns
		- alias - alias human readable name for the long prometheus expression
		- component - component to attach to an expression like API, infra etc
		- metric - prometheus metric expression
                - context - optional context object

## API Design


### Create a new alert

POST /alerts

Based on the manager, System will create alerts in the underlying alerting manager.
Manager will be fetched from Environment variable.

Request

```
{
    "name": "Container Memory usage",
    "manager": "grafana",
    "description": "Fire an alert if the container memory usage goes above 80% within any namespace",
    "expression": "sum(rate(container_cpu_usage_seconds_total)  by (container, namespace) > 80",
    "severity": "warning",
    "category": "infrastructure",
    "interval": "10m",
    "frequency": "2m",
    "labels": {
        "component": "infra"
    },
    "annotations": {
        "summary": "high memory usage"
    },
    "metadata": {
        "metric": "sum(rate(container_cpu_usage_seconds_total)  by (container, namespace)",
        "operator": "gt",
        "threshold": "80"
    }
}

```

Response

```
{
    "id": "api.alert.create",
    "ver": "string",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        "id": "string"
    }
}

```

### Publish an alert.


GET /alerts/publish/{id}

On publish of an alert rule only the system will create the alert Rule in the underlying alerting manager such as Grafana or prometheus configured for this rule.

Response

```
{
    "id": "api.alert.publish",
    "ver": "string",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        "id": "string"
    }
}

```

### Retrieve a list of all alerts.


POST /alerts/search:

Request

```
{
  "request": {
    "filters": {},
    "limit: "",
    "offset": ""
  }
}

```

Response

```
{
  "id": "api.alert.list",
  "ver": "1.0.0",
  "params": {
    "resmsgid": "string",
    "msgid": "string",
    "status": "string",
    "err": "string",
    "errmsg": "string"
  },
  "responseCode": "string",
  "result": {
    "alerts": [
        {
        ...alert metadata
        }
    ],
    "count": 1
  }
}

```

### Retrieve details of a specific alert.


GET /alerts/{id}

Response
```
{
    "id": "api.alert.get",
    "ver": "1.0.0",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        ...alert metadata
    }
}

```


### Update an existing alert.


PUT /alerts/{id}

Note :- Update will change the status of the record back to draft.
User will have to publish again the same record for the effects to go live.

Request

```
{
    "name": "Container Memory usage",
    "manager": "grafana",
    "description": "Fire an alert if the container memory usage goes above 80% within any namespace"
}

```

Response

```
{
    "id": "api.alert.update",
    "ver": "string",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        "id": "string"
    }
}

```

### Retire an alert.


DELETE /alerts/{id}

Note:- This operation will delete the alert rule and associated policies from the underlying alert manager and the status is changed to retired.

User can re publish the record again in the future.
Web console UI will show the record as RETIRED. User will be given the option to re publish.

Response

```
{
    "id": "api.alert.delete",
    "ver": "string",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        "id": "string"
    }
}

```

### Escalate an alert.


GET /alerts/escalate/{alertId}

Escalate an alert that requires immediate attention.
Response

```
{
    "id": "api.alert.escalate",
    "ver": "string",
    "params": {
        "resmsgid": "string",
        "msgid": "string",
        "status": "string",
        "err": "string",
        "errmsg": "string"
    },
    "responseCode": "string",
    "result": {
        "id": "string"
    }
}

```

### Silence an Alert <TODO>


Approaches -

1 - An alert rule defines the conditions that trigger an alert. When an alert is triggered, it enters a specific state, such as "pending," "firing," or "resolved.". To silence an alert, you can modify the alert rule associated with it or set the state of the alert to "pending" or "suppressed.". In the new state it won't fire new alerts. This approach is used by Grafana alerting manager.

POST /alerts/silence - Silence alerts

Silences alerts based on the passed scope.

Request

```
{
    "startTime": "",
    "endTime": "",
    "scope": {
        "ruleName": "highDiskUsage",
         ...others
    }
}

```

---

## Query Builder Workflow


This  workflow will make it easy for the user to configure a new functional alert. User can visualize the query and threshold value in run time using a chart.

Chart will show both the query and configured threshold value in runtime.

Since prometheus metrics can be too long and are usually not in a human readable format. To solve this issue we created some alias to prometheus metric mapping API's. (Next Section)

Workflow - 

- User selects the component. For example - Infrastructure
- User will be shown a list of human readable metrics related to infrastructure component. Example - User selects CPU Usage (internally mapped to relevant prometheus metric).
- User selects a operator (greater than or less than).
- User selects the threshold value against the operator.
- User can visualize the whole workflow in an chart where both metric and threshold value is rendered.

[UI Query Builder Workflow](https://drive.google.com/file/d/14cOhv_u6zAQxFoo6Hfz9oDr1kXY18f0s/view?usp=share_link)

## Alias API 


Since prometheus metric can be too long. These API's will map and alias name to actual prometheus metric so that it can be shown in the UI. Also each metric is assigned a component.

UI will group all the metrics by the component and is used in the query builder workflow.


### Create new Metric


POST /alerts/metric/alias

This endpoint will create a new alias mapping for a metric

Request

```
{
    "alias": "Node CPU Usage (%)",
    "component": "Infrastructure",
    "metric": "(cluster:node_cpu:ratio_rate[$interval]{cluster=''}) * 100",
    "context": {
        "$interval": "5m"
    }
}
```


### Search Metrics 


POST  /alerts/metric/search

This endpoint will fetch all the mappings based on the passed filters. Filter can be a component. 

Request

```
{
    "request": {
        "filters": {
            "component": "infrastructure"
        }
    }
}
```

### Update Metric

PATCH /alerts/metrics/{{id}}
Request

```
{
   "metric": "new metric expression"
}

```

### Delete Metric

DELETE /alerts/metrics/{{id}}

---

## Notification Channel API 

### Notification Channel Table:

```
- Columns:
	- id (Primary Key): Unique identifier for the notification Channel.
	- manager(String): Name of the alerting manager used. Enum (prometheus, grafana etc).
            - status (String): status Enum(live, draft, retired)
	- name(String): Unique Name of the Notification Channel.
	- type(String): Type of the Supported Notification Channel. Enum(Slack, Email etc).
	- config(JSON): configurations required for the notification channel to work.
        -  createdBy: User or system that created the channel.
	- createdAt: Timestamp indicating when the channel was created.
	- updatedBy: User of system that updated the channel.
	- updatedAt: Timestamp indicating when the channel was updated.

```

[Creation Workflow Diagram](https://drive.google.com/file/d/1VpRlCJZtfzyAhed5baL1KnhQniUJzzyu/view)


### API DESIGN

Headers

```
Accept: application/json
Content-Type: application/json

```

### Supported Channels Master Data

GET /alerts/notification/supported-channels

This endpoint should return list of all the supported channels Types masterdata in the system.


### Create channel


POST /alerts/notification

This endpoint is used to create a new notification Channel in the system based on the selected manager.

Request Example for Slack Channel

```
{
    "manager": "grafana",
    "name": "Slack Notification Channel",
    "type": "Slack",
    "config": {
        "webHookUrl": "",
        "channel": "grafana-alerts"
    }
}

```

Request Example for Email Channel

```
{
    "manager": "grafana",
    "name": "functional-metrics-email",
    "type": "email",
    "config": {
        "recipientAddresses": "yravinderkumar33@gmail.com;ravinder@sanketika.in",
        "subject": "Obsrv Prod Alert"
    }
}
```

### Publish Channel


GET /alerts/notification/publish/${id}

This endpoint will take the config and create a notification channel in the underlying alerting manager based on the selected manager type.


### Update channel


PATCH /alerts/notification/${id}

This endpoint is used to update a new notification Channel in the system.

Request

```
{
    "config": {
        "webHookUrl": ""
    }
}

```

### Delete channel


DELETE /alerts/notification/${id}


### Get all channels

POST /alerts/notification/search

Request

```
{
  "request": {
    "filters": {},
    "limit: "",
    "offset": ""
  }
}

```

### Get channel by id


GET /alerts/notification/${id}

### Test notification Channel


POST /alerts/notification/test/${id}

This endpoint is used to send a test message to the channel to verify the delivery or channel configuration. 
Based on the config set for this channel. System will send out a test message.

Request 

```
{
    "message": "Hey There Testing !!"
}
```

Note:- This feature is available once the channel is in live state. It will appear as a dialog box in the UI.

[UI Screen To Send Test Message to a channel](https://drive.google.com/file/d/1RRWIx8O2FcIjmpp8zTsmVLWfe8VGchcN/view?usp=share_link)


### Attaching a channel to Rule.

Problem statement - Once a channel is created and published, It needs to attached to an alert.

Solution:- 
1 - User needs to create and publish a channel
2 - While creating the alert,  user will be given the option to select from a pre configured list of channels.
3- User selects a channel and internally it gets linked to respective channel.

[UI Screen to attach a rule to a notification channel](https://drive.google.com/file/d/1cvvL8IYEStxD-hmH2IpC79kLW7ylMANG/view?usp=share_link)


## UI Screens

[Email Notification Channel (Creation)](https://drive.google.com/file/d/1fsJXGjXJLRI3P2R41cR3PucGEL2g7mXy/view?usp=share_link)

[Slack Notification Channel (Creation)](https://drive.google.com/file/d/1pDNBgcQ6hgWMQM82NWUy64ZEUGGsz5Ai/view?usp=share_link)

[List Notification Channels Page](https://drive.google.com/file/d/1117ACv7EACHKsLPQqvtjfOF9xnn5vqgo/view?usp=share_link)

[Notification Channel Details Page](https://drive.google.com/file/d/19bbf-mH6WTEKU-IuoCwdbs0AlkkPFpUp/view?usp=share_link)

[Alert Rule Creation Form](https://drive.google.com/file/d/1KMgby2Vr5uqs_NXoaaSxmjeaX6bRubgT/view?usp=share_link)

[Query Builder Component](https://drive.google.com/file/d/14q4qaor8TGXrK5aHTXVbKuLJEYYsBaJn/view?usp=share_link)

[Alerts List Page](https://drive.google.com/file/d/1-ZJ0AiA7Lky_J4-IMrGKrHGlphznOLUO/view?usp=share_link)

[Alerts Detail Page](https://drive.google.com/file/d/1zxf47M54M4VFr8zW-J0MGgT0a9JAhEdc/view?usp=share_link)

[UI Screen to attach a Rule to a notification channel](https://drive.google.com/file/d/1cvvL8IYEStxD-hmH2IpC79kLW7ylMANG/view?usp=share_link)

[UI Screen To Send Test Message to a channel](https://drive.google.com/file/d/1RRWIx8O2FcIjmpp8zTsmVLWfe8VGchcN/view?usp=share_link)

## Query builder

POST - /alerts/query/build

models will define all the operands which are required in the expression refId - reference to the operand to be used in the further operations labels - Optional - If given will add the labels to the operands.

Supported binary operations

+, -, *, /, %, ^, !=, ==, >, <, >=, <=, and , or

Request

Example - 1

```
{
    "models": [
        {
            "refId": "A",
            "expr": "nodeTotalApiCalls",
            "labels": [
                {
                    "key": "job",
                    "operator": "=",
                    "value": "web-console-ext"
                },
                {
                    "key": "component",
                    "operator": "=",
                    "value": "infra"
                }
            ]
        },
        {
            "refId": "B",
            "expr": "20"
        }
    ],
    "operations": [
        {
            "type": "binary",
            "operation": "lt",
            "params": [
                "A",
                "B"
            ]
        }
    ]
}

```
Result - nodeTotalApiCalls{job="web-console-ext", component="infra"} < 20

Example - 2

```
{
    "models": [
        {
            "refId": "A",
            "expr": "nodeFailedApiCalls",
            "labels": [
                {
                    "key": "job",
                    "operator": "=",
                    "value": "web-console-ext"
                },
                {
                    "key": "component",
                    "operator": "=",
                    "value": "infra"
                }
            ]
        },
        {
            "refId": "A",
            "expr": "nodeTotalApiCalls",
            "labels": [
                {
                    "key": "job",
                    "operator": "=",
                    "value": "web-console-ext"
                },
                {
                    "key": "component",
                    "operator": "=",
                    "value": "infra"
                }
            ]
        },
        {
            "refId": "C",
            "expr": 10
        }
    ],
    "operations": [
        {
            "index": 0,
            "type": "binary",
            "operation": "/",
            "params": [
                "A",
                "B"
            ],
            "refId": "D"
        },
        {
            "index": 1,
            "type": "binary",
            "operation": "lt",
            "params": [
                "D",
                "C"
            ]
        }
    ]
}

```

Result -  (nodeFailedApiCalls{job="web-console-ext", component="infra"} / nodeTotalApiCalls{job="web-console-ext", component="infra"} ) < 10

Example - 3

```
{
    "models": [
        {
            "refId": "A",
            "expr": "nodeFailedApiCalls",
            "labels": [
                {
                    "key": "job",
                    "operator": "=",
                    "value": "web-console-ext"
                }
            ]
        },
        {
            "refId": "B",
            "expr": 1
        }
    ],
    "operations": [
        {
            "index": 0,
            "type": "unary",
            "operation": "sum",
            "context": {
                "by": "job"
            },
            "params": [
                "A"
            ],
            "refId": "C"
        },
        {
            "index": 1,
            "type": "binary",
            "operation": "lt",
            "context": {
                "by": "job"
            },
            "params": [
                "C",
                "B"
            ]
        }
    ]
}

```
Result = (sum by (job) nodeTotalApiCalls{job="web-console-ext"}) < 1


Actions Handler API for alerts <TODO>