## SSH
You can run `holy server ssh [name]` to SSH into a server.

If you prefer to do this manually you can find the SSH key by running `holy server info [name]`.

## SSH Config
You can run `holy server ssh [name] --save` to save the SSH details into `~/.ssh/config`.

Then you can run `ssh [name]` later.

## SSH from VS Code
Follow the SSH config step above.

From VS Code ensure the [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) extension is installed. Open the command palette and search for `Remote-SSH: Connect to Host...` if you have followed the steps above you should see your server in the list.