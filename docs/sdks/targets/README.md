# Channels.Targets

## Overview

Operations related to channel target configuration. A channel target           links a channel to an agent, allowing users to communicate with the agent through that           channel. For more information, see           [Console docs](https://docs.syllable.ai/Resources/Channels).

### Available Operations

* [available_targets](#available_targets) - Available Targets List
* [list](#list) - Get Channel Targets
* [create](#create) - Assign A Channel Target
* [get_by_id](#get_by_id) - Get A Channel Target
* [update](#update) - Edit Channel Target

## available_targets

List available phone numbers. With target_mode, other modes remain independently assignable.

Omitting target_mode preserves the original behavior of excluding every assigned number.

### Example Usage

<!-- UsageSnippet language="python" operationID="available_targets" method="get" path="/api/v1/channels/available-targets" -->
```python
import os
from syllable_sdk import SyllableSDK, models


with SyllableSDK(
    api_key_header=os.getenv("SYLLABLESDK_API_KEY_HEADER"),
) as ss_client:

    res = ss_client.channels.targets.available_targets(page=0, limit=25, search_fields=[
        models.AvailableTargetProperties.TARGET,
    ], search_field_values=[
        "Some Object Name",
    ], start_datetime="2023-01-01T00:00:00Z", end_datetime="2024-01-01T00:00:00Z")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                              | Type                                                                                                                                                   | Required                                                                                                                                               | Description                                                                                                                                            | Example                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`                                                                                                                                                 | *OptionalNullable[int]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The page number from which to start (0-based)                                                                                                          | 0                                                                                                                                                      |
| `limit`                                                                                                                                                | *Optional[int]*                                                                                                                                        | :heavy_minus_sign:                                                                                                                                     | The maximum number of items to return                                                                                                                  | 25                                                                                                                                                     |
| `search_fields`                                                                                                                                        | List[[models.AvailableTargetProperties](../../models/availabletargetproperties.md)]                                                                    | :heavy_minus_sign:                                                                                                                                     | String names of fields to search. Correspond by index to search field values                                                                           | name                                                                                                                                                   |
| `search_field_values`                                                                                                                                  | List[*str*]                                                                                                                                            | :heavy_minus_sign:                                                                                                                                     | Values of fields to search. Correspond by index to search fields. Unless field name contains "list", an individual search field value cannot be a list | Some Object Name                                                                                                                                       |
| `order_by`                                                                                                                                             | [OptionalNullable[models.AvailableTargetProperties]](../../models/availabletargetproperties.md)                                                        | :heavy_minus_sign:                                                                                                                                     | The field whose value should be used to order the results                                                                                              |                                                                                                                                                        |
| `order_by_direction`                                                                                                                                   | [OptionalNullable[models.OrderByDirection]](../../models/orderbydirection.md)                                                                          | :heavy_minus_sign:                                                                                                                                     | The direction in which to order the results                                                                                                            |                                                                                                                                                        |
| `fields`                                                                                                                                               | List[[models.AvailableTargetProperties](../../models/availabletargetproperties.md)]                                                                    | :heavy_minus_sign:                                                                                                                                     | The fields to include in the response                                                                                                                  |                                                                                                                                                        |
| `start_datetime`                                                                                                                                       | *OptionalNullable[str]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The start datetime for filtering results                                                                                                               | 2023-01-01T00:00:00Z                                                                                                                                   |
| `end_datetime`                                                                                                                                         | *OptionalNullable[str]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The end datetime for filtering results                                                                                                                 | 2024-01-01T00:00:00Z                                                                                                                                   |
| `target_mode`                                                                                                                                          | [OptionalNullable[models.TargetModes]](../../models/targetmodes.md)                                                                                    | :heavy_minus_sign:                                                                                                                                     | Exclude assignments in this mode only. Omit to exclude all assigned numbers.                                                                           |                                                                                                                                                        |
| `retries`                                                                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                       | :heavy_minus_sign:                                                                                                                                     | Configuration to override the default retry behavior of the client.                                                                                    |                                                                                                                                                        |

### Response

**[models.ListResponseAvailableTarget](../../models/listresponseavailabletarget.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |

## list

List channel targets for the current suborg.

Supports the standard `ListManager` filters via `search_fields`/`search_field_values`. In
addition to `target_mode` (single value), `target_mode_list` accepts a comma-separated list of
modes (e.g. `voice,sms`) and matches targets whose mode is any of the listed values. Whitespace
around tokens is tolerated and empty tokens are ignored. If both `target_mode` and
`target_mode_list` are supplied, the two filters are combined with AND. `target_mode_list` is
filter-only and cannot be used as `order_by`.

`experiment_status` filters on the highest-priority non-deleted experiment status for each
target: `running`, `paused`, `draft`, then `stopped`. Use `none` to match
targets with no experiments. It is filter-only and cannot be used as `order_by`.

### Example Usage

<!-- UsageSnippet language="python" operationID="channel_targets_list" method="get" path="/api/v1/channels/targets" -->
```python
import os
from syllable_sdk import SyllableSDK, models


with SyllableSDK(
    api_key_header=os.getenv("SYLLABLESDK_API_KEY_HEADER"),
) as ss_client:

    res = ss_client.channels.targets.list(page=0, limit=25, search_fields=[
        models.ChannelTargetProperties.AGENT_ID,
    ], search_field_values=[
        "Some Object Name",
    ], order_by=models.ChannelTargetOrderProperties.TARGET, start_datetime="2023-01-01T00:00:00Z", end_datetime="2024-01-01T00:00:00Z")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                              | Type                                                                                                                                                   | Required                                                                                                                                               | Description                                                                                                                                            | Example                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`                                                                                                                                                 | *OptionalNullable[int]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The page number from which to start (0-based)                                                                                                          | 0                                                                                                                                                      |
| `limit`                                                                                                                                                | *Optional[int]*                                                                                                                                        | :heavy_minus_sign:                                                                                                                                     | The maximum number of items to return                                                                                                                  | 25                                                                                                                                                     |
| `search_fields`                                                                                                                                        | List[[models.ChannelTargetProperties](../../models/channeltargetproperties.md)]                                                                        | :heavy_minus_sign:                                                                                                                                     | String names of fields to search. Correspond by index to search field values                                                                           | name                                                                                                                                                   |
| `search_field_values`                                                                                                                                  | List[*str*]                                                                                                                                            | :heavy_minus_sign:                                                                                                                                     | Values of fields to search. Correspond by index to search fields. Unless field name contains "list", an individual search field value cannot be a list | Some Object Name                                                                                                                                       |
| `order_by`                                                                                                                                             | [OptionalNullable[models.ChannelTargetOrderProperties]](../../models/channeltargetorderproperties.md)                                                  | :heavy_minus_sign:                                                                                                                                     | The field whose value should be used to order the results                                                                                              | target                                                                                                                                                 |
| `order_by_direction`                                                                                                                                   | [OptionalNullable[models.OrderByDirection]](../../models/orderbydirection.md)                                                                          | :heavy_minus_sign:                                                                                                                                     | The direction in which to order the results                                                                                                            |                                                                                                                                                        |
| `fields`                                                                                                                                               | List[[models.ChannelTargetProperties](../../models/channeltargetproperties.md)]                                                                        | :heavy_minus_sign:                                                                                                                                     | The fields to include in the response                                                                                                                  |                                                                                                                                                        |
| `start_datetime`                                                                                                                                       | *OptionalNullable[str]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The start datetime for filtering results                                                                                                               | 2023-01-01T00:00:00Z                                                                                                                                   |
| `end_datetime`                                                                                                                                         | *OptionalNullable[str]*                                                                                                                                | :heavy_minus_sign:                                                                                                                                     | The end datetime for filtering results                                                                                                                 | 2024-01-01T00:00:00Z                                                                                                                                   |
| `retries`                                                                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                       | :heavy_minus_sign:                                                                                                                                     | Configuration to override the default retry behavior of the client.                                                                                    |                                                                                                                                                        |

### Response

**[models.ListResponseChannelTargetResponse](../../models/listresponsechanneltargetresponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |

## create

Assign A Channel Target

### Example Usage

<!-- UsageSnippet language="python" operationID="channel_targets_create" method="post" path="/api/v1/channels/{channel_id}/targets" -->
```python
import os
from syllable_sdk import SyllableSDK, models


with SyllableSDK(
    api_key_header=os.getenv("SYLLABLESDK_API_KEY_HEADER"),
) as ss_client:

    res = ss_client.channels.targets.create(channel_id=824809, channel_target_create_request={
        "agent_id": 1,
        "channel_id": 1,
        "target": "+19995551234",
        "target_mode": models.TargetModes.EMAIL,
        "fallback_target": "+19995551235",
        "is_test": True,
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `channel_id`                                                                    | *int*                                                                           | :heavy_check_mark:                                                              | N/A                                                                             |
| `channel_target_create_request`                                                 | [models.ChannelTargetCreateRequest](../../models/channeltargetcreaterequest.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `retries`                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                | :heavy_minus_sign:                                                              | Configuration to override the default retry behavior of the client.             |

### Response

**[models.ChannelTargetResponse](../../models/channeltargetresponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |

## get_by_id

Get A Channel Target

### Example Usage

<!-- UsageSnippet language="python" operationID="channel_targets_get_by_id" method="get" path="/api/v1/channels/{channel_id}/targets/{target_id}" -->
```python
import os
from syllable_sdk import SyllableSDK


with SyllableSDK(
    api_key_header=os.getenv("SYLLABLESDK_API_KEY_HEADER"),
) as ss_client:

    res = ss_client.channels.targets.get_by_id(channel_id=184507, target_id=235358)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `channel_id`                                                        | *int*                                                               | :heavy_check_mark:                                                  | N/A                                                                 |
| `target_id`                                                         | *int*                                                               | :heavy_check_mark:                                                  | Target record ID, rather than a phone number                        |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.ChannelTargetResponse](../../models/channeltargetresponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |

## update

Update channel target by ID.

Stop running experiments and delete drafts on the target before changing its linked agent.

### Example Usage

<!-- UsageSnippet language="python" operationID="channel_targets_update" method="put" path="/api/v1/channels/{channel_id}/targets/{target_id}" -->
```python
import os
from syllable_sdk import SyllableSDK, models


with SyllableSDK(
    api_key_header=os.getenv("SYLLABLESDK_API_KEY_HEADER"),
) as ss_client:

    res = ss_client.channels.targets.update(channel_id=508167, target_id=880236, channel_target_update_request={
        "agent_id": 1,
        "channel_id": 1,
        "target": "+19995551234",
        "target_mode": models.TargetModes.EMAIL,
        "fallback_target": "+19995551235",
        "is_test": True,
        "id": 1,
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                       | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `channel_id`                                                                    | *int*                                                                           | :heavy_check_mark:                                                              | N/A                                                                             |
| `target_id`                                                                     | *int*                                                                           | :heavy_check_mark:                                                              | Target record ID, rather than a phone number                                    |
| `channel_target_update_request`                                                 | [models.ChannelTargetUpdateRequest](../../models/channeltargetupdaterequest.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `retries`                                                                       | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                | :heavy_minus_sign:                                                              | Configuration to override the default retry behavior of the client.             |

### Response

**[models.ChannelTargetResponse](../../models/channeltargetresponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |