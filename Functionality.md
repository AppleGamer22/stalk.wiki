# `watch` Sub-command
The arguments have to be existing files, that the user running the command can read.

## `-c`/`--command` Flag
This flag specifies the command to be stopped and  re-run after each file system event.

## `-v`/`--verbose` Flag
This flag enables more detailed logs to be printed regarding file system events.

# `wait` Sub-command
The arguments have to be existing files, that the user running the command can read. This command is meant to be integrated inside other scripts, which is why **it only waits for a single file system event** before terminating.


# `version` Sub-command
## `-v`/`--verbose` Flag
* If this flag is provided, the following details are printed to the screen:
	1. semantic version number
	2. commit hash
	3. Go compiler version
	4. processor architecture & operating system
* Otherwise, only the semantic version number is printed.