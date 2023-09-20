## Ports
To control inbound traffic you can use the `holy server port` command. Examples:

```
# Open port 80 to the world:

holy server port my_server --action=open --port=80

# Close port 80 to the world:

holy server port my_server --action=close --port=80

# Open port 80 to a specific IP address:

holy server port my_server --action=open --port=80 --ip=1.2.3.4
```

By default ports 22 (SSH), 80 (HTTP) and 443 (HTTPS) are open to the world when you run `holy server create` unless you specify using the `--ports` option.

## Security
You can have ports open to the world and also restricted to certain IP addresses. If a port has been open to the world you must close it first before restricting.

```bash
# Close to the world
holy server port [name] --action=close --port=22

# Open to specific IP's
holy server port [name] --action=open --port=22 --ip=1.2.3.4
holy server port [name] --action=open --port=22 --ip=5.6.7.8

# Close to specific IP
holy server port [name] --action=close --port=22 --ip=5.6.7.8
```