## List all servers

```bash
holy server list

# Filter to just servers running
holy server list --running
```

## Stop a server
`holy server stop [name]`

If you stop and start your server you will receive a new IP address, which will have to be updated manually if you have saved it in your SSH config file.

## Start a server
`holy server start [name]`

## Delete a server
`holy server delete [name]`

The volume and data will be deleted if you delete the server so make sure to create a snapsnot (backup) if required.

## View info about a server
`holy server info [name]`