## Install Python
Please make sure you have Python 3.9 or newer (`python --version`).

If the `python` command is not found try `python3` instead. Otherwise install following this [guide](https://realpython.com/installing-python/).

## Install Pip
Pip is a package manager for Python. If the `pip` command is not found try `pip3` instead. Otherwise install following this [guide](https://pip.pypa.io/en/stable/installation/).

## Install Holy
```bash
pip install holy-cli
```

If you see this warning:

```
WARNING: The script holy is installed in '/home/yourusername/.local/bin' which is not on PATH.
```

Then set your `PATH` environment variable before running the `holy` command:

```
export PATH="$HOME/.local/bin:$PATH"
```

You should also add this to your dotfiles shell script (e.g. `~/.bash_profile` or `~/.bashrc`) so that you do not need to run this each time:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bash_profile
```

Alternatively you can run the pip install command with `sudo`.