This page covers the features added in the MarvinMake fork: command line mode, automatic configuration snapshots with rollback, and diagnostic report.


## Command Line
<hr>

Without argument, `helper` opens the interactive menu as usual. Commands can also be used directly from SSH:

| Command | Description |
| :--- | :--- |
| `helper list` | List features available for your printer, with their id |
| `helper status` | Show installed features |
| `helper install <id> [-y]` | Install a feature. `-y` answers yes to confirmations |
| `helper remove <id> [-y]` | Remove a feature |
| `helper diag` | Run diagnostic (see below) |
| `helper snapshot` | Take a configuration snapshot now |
| `helper snapshots` | List configuration snapshots, most recent first |
| `helper restore <number>` | Restore a configuration snapshot |
| `helper version` | Show script version |
| `helper help` | Show help |

Examples:

```
helper list
helper install kamp -y
helper remove buzzer_support
```

The same checks as in the menus are applied: missing prerequisites (Moonraker, Entware, Klipper Gcode Shell Command...) are reported and nothing is installed.

!!! Note
    `-y` only answers the "Are you sure?" confirmation. Some features still ask their own questions (USB camera resolution, Guppy Screen build).


## Automatic Configuration Snapshots
<hr>

Before every install, remove, customize or tools action that can change the configuration, a snapshot of these files is saved:

- `printer.cfg`
- `moonraker.conf`
- `gcode_macro.cfg`

The last 10 snapshots are kept in `/usr/data/helper-script-backup/config-snapshots`.

To restore one:

- From the menu: `[Backup & Restore] Menu` → `Restore automatic configuration snapshot`.
- From SSH: `helper snapshots` then `helper restore <number>`.

The current configuration is saved before restoring, so a restoration can always be undone. Klipper is restarted after restoration.

!!! Note
    Only these configuration files are restored. Files installed by a feature are kept: use `[Remove] Menu` to uninstall a feature completely.


## Automatic Rollback
<hr>

After an action, `printer.cfg` is checked. If the action added an `[include ...]` pointing to a file that does not exist (Klipper would refuse to start), the script shows the problem and offers to restore the snapshot taken just before the action.

With `-y` on the command line, the restoration is done automatically.


## Diagnostic
<hr>

Available from `[Tools] Menu` → `Run diagnostic` or with `helper diag`.

The report contains:

- Script version, printer model, firmware, RAM and disk usage.
- Klipper, Moonraker and Nginx processes, and Klipper state from Moonraker API.
- `printer.cfg` check: missing included files (error) and sections declared several times in the same file (warning).
- Installed features.
- Configuration snapshots.
- Last errors found in `klippy.log`.

The report is saved in `helper-diagnostic.txt` in the configuration folder, so it can be downloaded from Fluidd or Mainsail and shared when asking for help.


## Pinned Downloads
<hr>

Fluidd, Mainsail, Guppy Screen and GuppyFLO versions are defined in `scripts/versions.sh`. When a version is pinned, the downloaded archive is verified with its SHA-256 checksum and rejected if it does not match. A failed download is now reported instead of installing a broken archive.
