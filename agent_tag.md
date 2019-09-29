# agent_tag
> `https://zingtree.com/api/agent_tag/{{apikey}}/{{agent login}}/{{tags}}`

Set or update comma-separated tags for an agent in your organisation

## Example

_`https://zingtree.com/api/agent_tag/…token…/bwinters@zingtree.com/tag_0,tag_1`_

```
{
    "op": "agent_tag",
    "result": "Success",
    "agent_login": "bwinters@zingtree.com"
}
```