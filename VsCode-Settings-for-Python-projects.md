Setup vscode's `settings.json` as

```json
{
    "python.testing.pytestArgs": [
        "tests"
    ],
    "python.testing.unittestEnabled": false,
    "python.testing.pytestEnabled": true,
    "terminal.integrated.env.osx": {
        "PYTHONPATH": "${workspaceFolder}",
    },
    "terminal.integrated.env.linux": {
        "PYTHONPATH": "${workspaceFolder}",
    },
    "terminal.integrated.env.windows": {
        "PYTHONPATH": "${workspaceFolder}",
    },
    "python.envFile": "${workspaceFolder}/.vscode/.env"
}
```

The file `${workspaceFolder}/.vscode/.env` should contain:
```
PYTHONPATH=./
```

The `terminal.integrated` settings are set based on [this](https://binx.io/2020/03/05/setting-python-source-folders-vscode/) article so that individual files may be debugged. 