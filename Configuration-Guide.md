Bot configuration is handled via the `config` command.

The default bot prefix is `$`. To list the config sub commands do `$help config`.

For an interactive mode guided config that covers the basics use the command `$config` by following the bot's instructions you would define the following
- Prefix
- Starting Level
- Starting Gold
- Retirement Level
- Character Creation Roles
- Reward Roles
- Config Roles




There are more variables that can be configured but the interactive mode covers the absolute basics required for basic functionality. 


## Listing the current configuration
Use `$config --list`

## Simple Variables

|Name | Description|Default Value|
|:----:|:---------:|:-----------:|
|Prefix|The bot's prefix. Only commands that start with this prefix will be read by the bot.| $|
|Starting Level| A number between 1 and 20 inclusive. It is the default starting character level when using the register command| 1|
|Starting gold| Default starting gold when using the reward command.| 0|
|retirement level| Any character that is retired and is below this level is deleted| 20|

### Prefix sub command
Use `$config --prefix` to have the bot show the current prefix. To set the prefix to say s/ or any other string use `$config --prefix s/`

### Starting Level sub command
use `$config --starting-level` to show the current starting level. To set it use `$config --starting-level 10`

### Starting gold sub command
Use `$config --starting-gold` to show the current starting gold. To set it use `$config --starting-gold 100.5`

### Retirement Level sub command
use `$config --retirement-level` to show the current retirement level. To set it use `$config --retirement-level 15`




