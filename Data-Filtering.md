This guide explains the rules for configuring filters in the `aw-sync-agent.yaml` file, allowing you to filter data records based on key-value conditions and replace values as specified.

### Filter Overview

The `aw-sync-agent.yaml` file supports three types of data filtering and one categorization filtering, which can be applied individually or mixed for advanced filtering needs:

1. **Plain Replace**: Replaces field values with specified new values when target conditions are met.
2. **Regex Replace**: Performs partial or full replacements using regex patterns for flexible matching and substitution.
3. **Drop Record**: Removes records entirely when the specified target conditions are met.
4. **Categorize Metric**: Assigns a category to the metric based on the target conditions.

These filtering methods can be combined in a single filter(except Categorize Metric), allowing you to replace some fields while dropping others based on the same or different conditions.
### Filter Format

```yaml
Filters:

  - Filter:
    filter-name: "Plain Replace of Data" ## Name of the filter (optional)
    watchers: ##(Optional) watchers where the filter will be applied. If empty, the filter will apply to all watchers
      - <watcher_name>

    target:  ## Conditions that if match , it will apply the filtering for the specific record
      - key: <key_name>
        value: <value_to_match> 
        .
        .
        .
      - key: <key_name>
        value: <value_to_match>

    plain_replace:  ## Mapping for Values to be plain replaced
      - key: <key_name>
        value: <new_value>
        .
        .
        .
      - key: <key_name>
        value: <new_value>
  - Filter:
      filter-name: "Partial Regex Replace of data" ## Name of the filter (optional)
      watchers: ##(Optional) watchers where the filter will be applied. If empty, the filter will apply to all watchers
        - <watcher_name>

      target:  ## Conditions that if match , it will apply the filtering for the specific record
        - key: <key_name>
          value: <value_to_match>
          .
          .
          .
        - key: <key_name>
          value: <value_to_match>

      regex_replace:  ## Mapping for Values to be replaced
        - key: <key_name>
          expression: <regex_expression>
          value: <new_value>
          .
          .
          .
        - key: <key_name>
          expression: <regex_expression>
          value: <new_value>
  - Filter:
      filter-name: "Drop of the Record" ## Name of the filter (optional)
      watchers: ##(Optional) watchers where the filter will be applied. If empty, the filter will apply to all watchers
        - <watcher_name>
      target:  ## Conditions that if match , it will apply the filtering for the specific record
        - key: <key_name>
          value: <value_to_match>
          .
          .
          .
        - key: <key_name>
          value: <value_to_match>
    
      drop: "true" ## if true, the record will be dropped if the target conditions are met
  - Filter:
      filter-name: "Categorize of a Metric" ## Name of the filter (optional)
      watchers: ## watchers where the filter will be applied (optional)
        - <watcher_name>
    
      target: ## Data Records that if match , do the filtering (mandatory)

        - key: <key_name>
          value: <value_to_match>
          .
          .
          .
        - key: <key_name>
          value: <value_to_match>
      category: <category> ## Categorization of the metric

```

### Filter Field Descriptions
| Field             | Description                                                                                                                                                                                                                                                                                                                                                                           |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **filter-name**   | (Optional) Specifies a name for the filter.                                                                                                                                                                                                                                                                                                                                           |
| **enabled**       | (Optional) If set to `false`, the filter will be disabled.                                                                                                                                                                                                                                                                                                                            |
| **watchers**      | (Optional) Specifies the watchers to apply the filter to, like `aw-watcher-window`. If this field is omitted or empty, the filter will apply to all watchers.                                                                                                                                                                                                                         |
| **target**        | Contains key-value pairs that the data record must match for filtering to occur. Each entry includes: <br> - **key**: The data field name, e.g., app. <br> - **value**: A regex pattern to match against the field's value.                                                                                                                                                           |
| **plain_replace** | Specifies key-value pairs for replacement. If the target key-values match, the specified keys in replace will be updated to the new values in the data record. Each entry includes: <br> - **key**: The field name to replace. <br> - **value**: The new value for the specified key.                                                                                                 |
| **regex_replace** | Specifies key-value pairs for replacement using regex patterns. If the target key-values match, the specified keys in replace will be updated to the new values in the data record. Each entry includes: <br> - **key**: The field name to replace. <br> - **expression**: A regex pattern to match against the field's value. <br> - **value**: The new value for the specified key. |
| **drop**          | If set to `true`, the record will be dropped if the target conditions are met.                                                                                                                                                                                                                                                                                                        |
| **category**      | Specifies the category of the metric                                                                                                                                                                                                                                                                                                                                                  |
### Filter Examples

#### Plain Replace of Data

This filter configuration performs a plain text replacement on data records.

```yaml
- Filter:
    watchers:  ## watchers where the filter will be applied. If empty, the filter will apply to all watchers
      - "aw-watcher-window"
    
    target: ## Data Records that if match , do the filtering for the specific record
      - key: "app" ## key to filter on
        value: "Google.*" ## value to filter on RegEX
    
      - key: "title" ## key to filter on     
        value: "mail.*"  ## value to filter on RegEX
    
    plain_replace:  ## key value pairs to replace e.g. on the key `title` replace its value with `Email`
      - key: "title"  ## key of record
        value: "Email" ## value to replace

```

**Explanation**:

- **watchers**: Applies this filter to `aw-watcher-window` only. If empty, the filter would apply to all watchers.

- **target**: Specifies matching conditions:

    - `app` must match `"Google.*"` (e.g., "Google Chrome").
    - `title` must match `"mail.*"` (e.g., "mail - Inbox").


Both conditions must match for the filter to apply.

- **plain_replace**: When the `target` conditions are met, this section replaces plain values in the matching record:
    - Sets the title field to "Email".

**Outcome**: For records in `"aw-watcher-window"` where `app` starts with "Google" and `title` starts with "mail," this filter changes the `title` field’s value to `"Email"`.
#### Regex Replace of Data

This filter configuration performs a partial regex replacement on data records.

```yaml
- Filter:
    filter-name: "Partial Regex Replace of data" ## Name of the filter (optional)
    enable: "false" ## Enable the filter
    watchers: ## watchers where the filter will be applied (optional)
      - "aw-watcher-window"
    
    target: ## Data Records that if match , do the filtering (mandatory)
    
      - key: "app" ## key to filter on
        value: "Google.*" ## value to filter on REGEX
    
      - key: "title" ## key to filter on
        value: "test.*" ## value to filter on REGEX
    
    regex-replace: ## key value pairs to replace e.g. on the key `title` replace its value with `Email`
    
      - key: "title" ## key of record
        expression: "test.*" ## REGEX to replace
        value: "Email" ## value to replace
```

**Explanation**:

- **filter-name**: Specifies a name for the filter.
- **enable**: Indicates whether the filter is enabled (`false` means the filter is disabled).
- **watchers**: Applies this filter to `aw-watcher-window` only. If empty, the filter would apply to all watchers.
- **target**: Specifies matching conditions:
    - `app` must match `"Google.*"` (e.g., "Google Chrome").
    - `title` must match `"test.*"` (e.g., "test case").
- **regex-replace**: When the `target` conditions are met, this section replaces values in the matching record using regex:
    - For the `title` field, if a part of `title` matches the regex `"test.*"`, it will be replaced with `"Email"`.

#### Categorizing a Metric

This filter configuration drops data records that match specified conditions.

```yaml
- Filter:
    filter-name: "Email Category" ## Name of the filter (optional)
    watchers: ## watchers where the filter will be applied (optional)
    - "aw-watcher-window"
    
    target: ## Data Records that if match , do the filtering (mandatory)
    
    - key: "app" ## key to filter on
      value: "Google.*" ## value to filter on REGEX
    
    - key: "title" ## key to filter on
      value: "mail.*" ## value to filter on REGEX
    category: "Email" ## Categorization of the metric
```

**Explanation**:

- **filter-name**: Specifies a name for the filter.
- **watchers**: Applies this filter to `aw-watcher-window` only. If empty, the filter would apply to all watchers.
- **target**: Specifies matching conditions:
    - `app` must match `"Google.*"` (e.g., "Google Chrome").
    - `title` must match `"test.*"` (e.g., "test case").
- **category**: Adds to the metric the category `Email` so it can be categorized in the Grafana Dashboards.

> [!Caution]
> - If the category is not specified, the metric will be categorized as `Other` by default.
> - The category field is case-sensitive.
> - The category field is optional, but it is recommended to categorize the metrics for better visualization in Grafana Dashboards.
> - The category field CANNOT be used in combination with other filters at the same time.

#### Drop of the Record

This filter configuration drops data records that match specified conditions.

```yaml
- Filter:
  filter-name: "Drop of the Record" ## Name of the filter (optional)
  watchers: ## watchers where the filter will be applied (optional)
    - "aw-watcher-window"

  target: ## Data Records that if match , do the filtering (mandatory)

    - key: "app" ## key to filter on
      value: "Google.*" ## value to filter on REGEX

    - key: "title" ## key to filter on
      value: "test.*" ## value to filter on REGEX
  drop: "true" ## Drop the record if matched
```

**Explanation**:

- **filter-name**: Specifies a name for the filter.
- **watchers**: Applies this filter to `aw-watcher-window` only. If empty, the filter would apply to all watchers.
- **target**: Specifies matching conditions:
    - `app` must match `"Google.*"` (e.g., "Google Chrome").
    - `title` must match `"test.*"` (e.g., "test case").
- **drop**: If set to `true`, the record will be dropped if the `target` conditions are met.


> [!Note]
> - Filters can be combined to perform multiple operations on the same data record(plain && regex replacement).
> - Filters are applied in the order they are defined in the configuration file.
> - Filters can be disabled by setting the `enabled` field to `false`.
> - Filters that have the drop field set to `true` will not perform any replacement operations.
> - Filters that have a category field must not perform any replacement operations otherwise it will be marked as invalid.