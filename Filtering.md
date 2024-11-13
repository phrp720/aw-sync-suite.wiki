
# Filters

This guide explains the rules for configuring filters in the `aw-sync-agent.yaml` file, allowing you to filter data records based on key-value conditions and replace values as specified.

## Format

```yaml
Filters:

  - Filter:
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

    replace:  ## Mapping for Values to be replaced
      - key: <key_name>
        value: <new_value>
        .
        .
        .
      - key: <key_name>
        value: <new_value>
      

```

## Field Descriptions

- **watchers**(Optional): Specifies the watchers to apply the filter to, like `aw-watcher-window`. If this field is omitted or empty, the filter will apply to all watchers.

- **target**: Contains key-value pairs that the data record must match for filtering to occur. Each entry includes:
  - **key**: The data field name, e.g., app.
  - **value**: A regex pattern to match against the field's value.
  
- **replace**: Specifies key-value pairs for replacement. If the target key-values match, the specified keys in replace will be updated to the new values in the data record. Each entry includes:
  - **key**: The field name to replace.
  - **value**: The new value for the specified key.

## Example

```yaml
Filters:

  - Filter:
    watchers:  ## watchers where the filter will be applied. If empty, the filter will apply to all watchers
      - "aw-watcher-window"

    target: ## Data Records that if match , do the filtering for the specific record
      - key: "app" ## key to filter on
        value: "Google.*" ## value to filter on RegEX
      
      - key: "title" ## key to filter on     
        value: "mail.*"  ## value to filter on RegEX

    replace:  ## key value pairs to replace e.g. on the key `title` replace its value with `Email`
      - key: "title"  ## key of record
        value: "Email" ## value to replace

```

**Explanation**:

- **watchers**: Applies this filter to `aw-watcher-window` only. If empty, the filter would apply to all watchers.

- **target**: Specifies matching conditions:

  - `app` must match `"Google.*"` (e.g., "Google Chrome").
  - `title` must match `"mail.*"` (e.g., "mail - Inbox").

  
Both conditions must match for the filter to apply.

- **replace**: When the `target` conditions are met, this section replaces values in the matching record:
  - Sets the title field to "Email".
  
**Outcome**: For records in `"aw-watcher-window"` where `app` starts with "Google" and `title` starts with "mail," this filter changes the `title` field’s value to `"Email"`.

