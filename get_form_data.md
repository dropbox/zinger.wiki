# get_form_data
> `https://zingtree.com/api/session/{{session ID}}/get_form_data`

Outputs JSON with form variables and values entered during a session

## Example

_`https://zingtree.com/api/session/…session_id…/get_form_data`_

```
{
    "op": "get_form_data",
    "agent_name": "Bob Winters",
    "agent_first_name": "Bob",
    "agent": "bwinters@zingtree.com",
    "organization": "Support Team",
    "score": "0"
}
```