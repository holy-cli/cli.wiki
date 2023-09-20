## List all servers

```bash
holy server list

# Filter to just servers running
holy server list --running
```

## Stop a server
`holy server stop [name]`

## Start a server
`holy server start [name]`

## Delete a server
`holy server delete [name]`

The volume and data will be deleted if you delete the server so make sure to create a snapsnot (backup) if required.

## View info about a server
`holy server info [name]`