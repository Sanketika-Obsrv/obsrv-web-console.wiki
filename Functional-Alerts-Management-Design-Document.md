# Introduction

The purpose of this design document is to outline the specifications and requirements for developing a CRUD API  to manage custom functional alerts. The API will be designed to work with various alerting managers such as Grafana Alerting Manager and Prometheus Alerting Manager, with the ability to extend it to other alerting managers in the future. 

The API will also persist alert metadata in a database table and provide additional functionality to take actions on alerts.

Goals and Objectives:

- Alert Creation: Provide an interface to create new alerts.
- Design should be extensible to support various alerting managers such as Grafana or prometheus.
- Alert Configuration Management: Allow users to manage existing alerts.Update metadata for a alert rule or  delete an alert rule etc.
- Alert Silencing: Provide the ability to silence alerts temporarily to suppress notifications during known events or maintenance activities.
- Alert Visualisation: Provide a dashboard or visualisation interface to view and monitor the status of alerts in real-time.
- Actions on alerts - Add Action Handler on each alert. Example increase node when disk usage is too high.
- Notification Channels: Support multiple notification channels (e.g., web-console, email, SMS). Web-console is by default enabled.
- Alert Escalation which requires immediate attention.
- Lifecyle management of an alert - Draft -> Live -> Retired

# Table Schema Design

1. Alerts table:

	- Columns:
		- id (Primary Key): Unique identifier for the alert.
		- manager(String): Name of the alerting manager used. Enum (prometheus, grafana etc)
		- name(String): Name of the alert.
		- status(String): current state of the alert rule (draft, live, retired)
		- description(String): Description of the alert.
		- expression(String): Expression or condition for the alert.
		- category(String): Enum (Infra, API, Ingestion, Processing etc)
		- severity(String): Severity level of the alert. Enum(critical, warning etc)
		- labels (Object): Labels if any.
		- annotations (Object) : Annotations if any.
		- frequency(String): Interval at which the rule is evaluated.
		- interval (String): Once the alerting condition is breached. It should persist for this interval to be in firing state.
		- metadata (Object). Optional metadata payload supported by underlying alerting manager.
		- createdBy: User or system that created the alert.
		- createdAt: Timestamp indicating when the alert was created.
		- updatedBy: User of system that updated the alert
		- updatedAt: Timestamp indicating when the alert was updated.

2. Silence Rules table:
	- Columns:
		- id (Primary Key): Unique identifier for the silence rule.
		- startTime: Start date and time of the silence rule.
		- endTime: End date and time of the silence rule.
		- scope (JSON) scope for the silence rule. Based on the scope passed, it'll silence all alerts which matches the scope.

# API Design

## Create a new alert

**POST** /alerts

Based on the manager, System will create alerts in the underlying alerting manager.

**Request**

```
{
    "id": "containerMemoryUsage",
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
    "metadata": {}
}
```

**Response**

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

## Retrieve a list of all alerts.

**POST** /alerts/search: 

**Request**
	
```
{
  "request": {
    "filters": {},
    "limit: "",
    "offset": ""
  }
}
```

**Response**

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

## Retrieve details of a specific alert.

**GET** /alerts/{alertId} 

**Response**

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

## Update an existing alert.

**PUT** /alerts/{alertId} 

**Request**
```
{
    "name": "Container Memory usage",
    "manager": "grafana",
    "description": "Fire an alert if the container memory usage goes above 80% within any namespace",
    "expression": "sum(rate(container_cpu_usage_seconds_total)  by (container, namespace) > 80"
}
```

**Response**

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

## Delete an alert.

**DELETE** /alerts/{alertId}

**Response**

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

## Publish an alert.

**GET** /alerts/publish/{alertId}

On publish of an alert rule only the system will go ahead and create the alert rules in the underlying alerting manager such as grafana or prometheus.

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

## Escalate an alert.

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


## Silence an Alert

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
        "labels": {
            "component": "Infrastructure"
        }
    }
}
```

# Query Builder API <TODO>

## 1 - Get list of all the metrics

GET /alerts/metrics

This endpoint will internally interact with the prometheus and list out all the available metrics available.

Response 

```
{
    "status": "success",
    "data": {
        "node_total_api_calls": [
            {
                "type": "counter",
                "help": "The total number of API calls made",
                "unit": ""
            }
        ],
        "node_failed_api_calls": [
            {
                "type": "counter",
                "help": "The total number of Failed API calls made",
                "unit": ""
            }
        ]
    }
}
```

## 2- Get metadata for a specific metric

POST /alerts/metric

This endpoint will fetch all the metadata for a given metric.
Metadata includes all the resolved values for the label

Request 

```
{
    "start": "",
    "end": "",
    "metric": "node_total_api_calls"
}
```

Response

```
{
    "status": "success",
    "data": [
        {
            "__name__": "node_total_api_calls",
            "endpoint": "http-web-console",
            "entity": "prometheus",
            "exported_endpoint": "/api/v1/query",
            "instance": "10.10.1.180:3000",
            "job": "web-console-ext",
            "namespace": "web-console",
            "pod": "web-console-567df9f98b-lzqvm",
            "release": "monitoring",
            "service": "web-console-ext"
        },
        {
            "__name__": "node_total_api_calls",
            "endpoint": "http-web-console",
            "entity": "prometheus",
            "exported_endpoint": "/api/v1/query_range",
            "instance": "10.10.1.180:3000",
            "job": "web-console-ext",
            "namespace": "web-console",
            "pod": "web-console-567df9f98b-lzqvm",
            "release": "monitoring",
            "service": "web-console-ext"
        }
    ]
}
```

## 3- Search Metrics

POST /alerts/metrics/search

This endpoint should be able to search all the metrics based on the passed payload. 
Payload can be a label name etc.

If the filters is not passed, it'll return all the metrics along with their resolved labels values.

Request 

```
{
    "filters": {
        "labels": {
            "component": "infrastructure"
        }
    }
}
```

Response

```
{
    "status": "success",
    "data": {
        "node_total_api_calls": [
            {
                "type": "counter",
                "help": "The total number of API calls made",
                "unit": "",
                "data": [
                    {
                        "__name__": "node_total_api_calls",
                        "endpoint": "http-web-console",
                        "entity": "prometheus",
                        "exported_endpoint": "/api/v1/query",
                        "instance": "10.10.1.180:3000",
                        "job": "web-console-ext",
                        "namespace": "web-console",
                        "pod": "web-console-567df9f98b-lzqvm",
                        "release": "monitoring",
                        "service": "web-console-ext",
                        "component": "infrastructure"
                    },
                    {
                        "__name__": "node_total_api_calls",
                        "endpoint": "http-web-console",
                        "entity": "prometheus",
                        "exported_endpoint": "/api/v1/query_range",
                        "instance": "10.10.1.180:3000",
                        "job": "web-console-ext",
                        "namespace": "web-console",
                        "pod": "web-console-567df9f98b-lzqvm",
                        "release": "monitoring",
                        "service": "web-console-ext",
                        "component": "infrastructure"
                    }
                ]
            }
        ]
    }
}
```

## 4 - Query builder

POST - /alerts/query/build

models will define all the operands<metric or literal value etc> which are required in the expression
refId - reference to the operand to be used in the further operations
labels - Optional - If given will add the labels to the operands.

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

Result - **nodeTotalApiCalls{job="web-console-ext", component="infra"} < 20**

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


Result -   **(nodeFailedApiCalls{job="web-console-ext", component="infra"} / nodeTotalApiCalls{job="web-console-ext", component="infra"} ) < 10**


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

Result = **(sum by (job) nodeTotalApiCalls{job="web-console-ext"}) < 1**


# Actions Handler API for alerts <TODO>


# Notification Channel API <TODO>


## 1. Notification Channel Table:
	- Columns:
		- id (Primary Key): Unique identifier for the notification Channel.
		- manager(String): Name of the alerting manager used. Enum (prometheus, grafana etc).
                - status (String): status Enum(live, draft, retired)
		- name(String): Unique Name of the Notification Channel.
		- type(String): Type of the Supported Notification Channel. Enum(Slack, Email etc).
		- config(JSON): configurations required for the notification channel to work.
	       - createdBy: User or system that created the channel.
		- createdAt: Timestamp indicating when the channel was created.
		- updatedBy: User of system that updated the channel.
		- updatedAt: Timestamp indicating when the channel was updated.

[Creation Workflow Diagram](https://drive.google.com/file/d/1VpRlCJZtfzyAhed5baL1KnhQniUJzzyu/view)

## API  DESIGN

Headers

```
Accept: application/json
Content-Type: application/json
```

## 1. Supported Channels Master data

GET /alerts/notification/supported-channels

This endpoint should return list of all the supported channels Types masterdata in the system.

## 2. create channel

POST /alerts/notification

This endpoint is used to create a new notification Channel in the system based on the selected manager.

Request 

```

{
    "manager": "grafana",
    "id": 1,
    "name": "Slack Notification Channel",
    "type": "Slack",
    "config": {
        "webHookUrl": "",
        "channel": "grafana-alerts",
        "matcher": {
            "labels": {
                "sendNotification": "slack"
            }
        }
    },
    "createdBy": "SYSTEM",
    "updatedBy": "SYSTEM",
    "createdAt": "2018-04-23T14:44:09+02:00",
    "updatedAt": "2018-08-20T15:47:49+02:00"
}
```

## 3. Publish Channel

GET /alerts/notification/publish/${id}

This endpoint will take the config and create a notification channel in the underlying alerting manager based on the selected manager type.


## 4. Update channel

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

## 5. Delete channel

DELETE /alerts/notification/${id}

## 6. Get all channels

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

## 7. Get channel by id 

GET /alerts/notification/${id}

## 8. Test notification Channel

GET /alerts/notification/test/${id}
