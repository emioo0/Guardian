# Guardian

A report system for Paper servers. Players report others through a small GUI, staff get notified right away and work through open reports with a few commands.

## Features

- `/report <player>` opens a menu with six reasons: cheating, insults, bug abuse, griefing, spam and other
- Staff are notified instantly about new reports, with a clickable message
- When a staff member joins, they see how many reports are still open
- Cooldown between reports (2 hours by default) to prevent spam
- Report history per player
- The reporter is told when their report has been handled
- Reports are stored in `reports.yml` with ID, reporter, reported player, reason, time and status
- Every message, the menu title, the reasons and their icons can be changed in `config.yml`

## Commands

| Command | Description | Permission |
|---|---|---|
| `/report <player>` | Report a player | `guardian.use` (everyone) |
| `/guardian list` | Show all open reports | `guardian.admin` |
| `/guardian history <player>` | Show all reports about a player | `guardian.admin` |
| `/guardian complete <id>` | Close a report and notify the reporter | `guardian.admin` |
| `/guardian reload` | Reload the configuration | `guardian.admin` |

## Requirements

- Paper 1.21.4 or newer
- Java 21

## Building

```
mvn clean package
```

The plugin jar is created in `target/`.

## Project structure

```
commands/   /report and /guardian
gui/        report reason menu
listeners/  menu clicks, staff notifications on join
manager/    config, cooldowns, report storage
model/      report data
```

---

Made by [NERLIX Studio](https://nerlix-studio.de)
