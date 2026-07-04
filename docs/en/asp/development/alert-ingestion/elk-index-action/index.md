# ELK Index Action

ELK Index Action polls alerts from an Elasticsearch index written by Kibana actions. It is useful when Kibana cannot directly POST to ASP Webhook, or when you prefer writing alert actions to Elasticsearch first and letting ASP pull them.

## How it works

```text
Kibana Rule
  -> Index Action writes to Elasticsearch index
  -> ASP ELK action worker polls Action Index
  -> Converts to Kibana webhook payload
  -> Writes to Redis Stream
  -> Module processes alert and generates Case / Alert / Artifact
```

## Configuration location

ELK connection, Action Index, polling interval, and read size are configured in [SIEM Settings](../../../settings/siem/#elk-index-action).

This page only explains the ingestion flow, Kibana action content, and worker execution.

## Create Index Connector

Create an Index Connector in Kibana to write actions to a specific Elasticsearch index.

![Create Index Connector](img_4.png)

![Configure Index Connector](img_5.png)

The index name is configurable, but it must match the Action Index in SIEM settings.

![Set Action Index](img_6.png)

## Kibana Action content

Create a Kibana Alert Rule and configure query conditions, execution schedule, and trigger conditions.

![Kibana Rule](img.png)

![Kibana Rule conditions](img_1.png)

Add an Index Action to the Rule and use the connector created earlier.

![Kibana Index Action](img_2.png)

![Kibana Action parameters](img_3.png)

The action document must contain the rule name and the matched original event. ASP reads:

| Field | Description |
| --- | --- |
| `rule.name` | Used as Stream name and alert rule name. |
| `context.hits` | Matched events. It can be an array or a JSON string. |

Example structure:

```json
{
  "@timestamp": "{{context.date}}",
  "rule": {
    "name": "{{rule.name}}"
  },
  "context": {
    "hits": "[{{context.hits}}]"
  }
}
```

After the Rule triggers, new alert documents appear in the Action Index.

![Action Index document](img_7.png)

## Worker Runtime and Verification

In Docker Compose production deployments, `asp-worker-elk-action` starts by default with the release package. Enablement, Action Index, polling interval, and read count are configured in [SIEM settings](../../../settings/siem/#elk-index-action); production deployments do not need manual startup arguments.

In source development environments, if you need to debug ELK Index Action directly, start the worker manually from the `backend` directory:

```bash
python manage.py run_elk_action_worker
```

View messages written by the worker in Redis or [Custom Console](../../custom-console/) to confirm that a Module can consume them.

![ELK Action Stream message](img_14.png)

## Difference from Webhook

| Method | Description |
| --- | --- |
| Webhook | SIEM directly POSTs to ASP `/api/webhook/kibana/` or `/api/webhook/splunk/`. |
| ELK Index Action | Kibana first writes actions to Elasticsearch index, then ASP worker polls and reads them. |

Both methods write to Redis Stream and then hand off processing to Modules.

## Recommendations

- If the network allows SIEM to directly access ASP, prefer Webhook.
- If it is more convenient for Kibana to write to Elasticsearch index, use ELK Index Action.
- Ensure `rule.name` and `context.hits` are complete in the action document.
- Confirm that `asp-worker-elk-action` is running; otherwise actions in the index will not be pulled and processed.
- For complete examples, see [Custom Module Examples](../../custom-examples/modules/).

## Next Steps

- [SIEM](../../../settings/siem/) — Configure ELK connection, Action Index, and polling parameters.
- [Module Development](../../module-examples/) — Write a Module that consumes the ELK Action Stream.
- [Custom Console](../../custom-console/) — Check Stream messages and Module loading status.
