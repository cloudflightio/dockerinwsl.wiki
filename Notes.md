## How long is the help on all windows versions?

Gathered using `((wsl --help) | measure).Count`


| Win Version                     | State               | Count |
| ------------------------------- | ------------------- | ----- |
| Win10 Pro 20H2 19042.1466       | Fresh               | 103   |
| Win10 Pro 20H2 19042.1466       | After wsl --install | 331   |
| Win10 Pro 21H2 19044.15         | After wsl --install | 331   |
| Win11 Enterprise 21H2 22000.434 | Fresh               | 112   |
| Win11 Enterprise 21H2 22000.434 | After wsl --install | 400   |

