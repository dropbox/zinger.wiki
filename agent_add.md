# agent_add

Adds a no-login agent to your organisation, so access must be through SSO

Example output:
```
{
    "op": "agent_add",
    "count": 1,
    "agent_name": "Bob Winters",
    "agent_login": "bwinters@zingtree.com"
}
```

Note: count returns 0 if operation runs into Schröd-zinger's agent