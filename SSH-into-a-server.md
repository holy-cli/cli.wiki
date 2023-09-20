## SSH
You can run `holy server ssh [name]` to SSH into a server.

If you specify an image ID when you create a server the SSH command will assume the username is `ec2-user`. If this is incorrect you can include the `--username` option to set it.

If you want to find the SSH key just run `holy server info [name]`.

## SSH config
You can run `holy server ssh [name] --save` to save the SSH details into `~/.ssh/config`.

Then you can run `ssh [name]` later or use with VS Code below.

## SSH from VS Code
Follow the SSH config step above.

From VS Code ensure the [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) extension is installed. Open the command palette and search for `Remote-SSH: Connect to Host...` if you have followed the steps above you should see your server in the list.

## Security
Ensure you have port 22 open on your server to allow SSH connections. By default this port is open to the world when you run `holy server create`.

If you want to restrict port 22 access to only your IP address run:

```bash
holy server port [name] --action=close --port=22
holy server port [name] --action=open --port=22 --ip=1.2.3.4
```

## Note
If you stop and start your server you will receive a new IP address, which will have to be updated manually if you have saved it in your SSH config file as above.