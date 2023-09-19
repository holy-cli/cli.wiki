## SSH
You can run `holy server ssh [name]` to SSH into a server.

If you prefer to do this manually you can find the SSH key by running `holy server info [name]`.

## SSH Config
You can run `holy server ssh [name] --save` to save the SSH details into `~/.ssh/config`.

Then you can run `ssh [name]` later.

## SSH from VS Code
Follow the SSH config step above.

From VS Code ensure the [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) extension is installed. Open the command palette and search for `Remote-SSH: Connect to Host...` if you have followed the steps above you should see your server in the list.

## Security
Ensure you have port 22 open on your server to allow SSH. By default this port is open to the world when you run `holy server create`.

If you want to restrict port 22 access to only your IP address run:

```
holy server port [name] --action=close --port=22
holy server port [name] --action=open --port=22 --ip=1.2.3.4
```

## Note
If you stop and start your server you will receive a new IP address, which will have to be updated manually if you have saved it in your SSH config file as above.