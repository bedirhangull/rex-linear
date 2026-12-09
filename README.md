# Linear for Rex

Pick one of your [Linear](https://linear.app) issues from the [Rex](https://www.superlogical.com/rex) command palette. The issue moves to In Progress and a window opens for it, named after it.

It adds two actions:

| In the command palette | Action | What it does |
| --- | --- | --- |
| Linear: Start an Issue | `linear_start` | Lists the issues assigned to you that are not finished. Tick one or several. Each one moves to In Progress and gets its own window. |
| Linear: Open an Issue in the Browser | `linear_open` | Lists the same issues and opens the one you pick on linear.app. |

Both take an issue's id, so they also work from a terminal or a script without the list:

```sh
rex do linear_start id=ENG-123
rex do linear_open id=ENG-123
```

## Install

```sh
git clone https://github.com/bedirhangull/rex-linear ~/.config/rex/plugins/linear
```

Add this to `~/.config/rex/init.lua`:

```lua
require("plugins.linear").setup()
```

Then reload:

```sh
rex config reload
```

It needs `curl`, and an API key for Linear.

## The API key

Create a personal API key in Linear, under Settings, Security & access. Do not put it in `init.lua`. The plugin looks for it in three places, in this order:

1. **A command you name.** Anything that prints the key works, which covers most password managers:

   ```lua
   require("plugins.linear").setup{
     key_command = { "op", "read", "op://Private/Linear/api key" },
   }
   ```

2. **The `LINEAR_API_KEY` environment variable**, if it is set where Rex starts. A variable set only in your shell's profile may not reach Rex.

3. **The macOS Keychain**, in an item named `linear-api-key`. This command creates it and asks for the key, so the key stays out of your shell history:

   ```sh
   security add-generic-password -a "$USER" -s linear-api-key -w
   ```

The key is read when an action needs it, held in memory for at most 30 seconds, and never written anywhere. It is given to `curl` on standard input, so it is never part of a command line, where other programs on the machine could read it.

## Options

Every option is optional.

| Option | Default | What it does |
| --- | --- | --- |
| `team` | every team | Only list one team's issues, by its key, such as `"ENG"`. |
| `states` | `{ "unstarted", "started" }` | Which issues to list, by the type of their workflow state: `triage`, `backlog`, `unstarted`, `started`, `completed` or `canceled`. Types, not names, so it works whatever your team calls its states. |
| `limit` | `50` | How many issues to list at most. The most recently updated come first. |
| `start` | `true` | Move a picked issue to In Progress. More exactly: an issue that has not been started moves to its team's first started state. One that is already started, done or canceled is left alone. `false` changes nothing in Linear. |
| `dir` | Rex's own | The folder the issue's window opens in. `~` works. |
| `command` | none | Text typed into the new window and run. See below. |
| `bind` | none | A key for Linear: Start an Issue, such as `"cmd+shift+l"`. |
| `key_command` | none | A command that prints the API key, as a list. |
| `on_pick` | none | A function called with each picked issue, in place of opening a window. See below. |

### A command for each issue

In `command`, `{id}`, `{title}`, `{branch}` and `{url}` stand for the issue's values. Each one arrives quoted for the shell as a single word, so a title with spaces, quotes or `$` in it is safe.

Check out the issue's branch, creating it the first time:

```lua
require("plugins.linear").setup{
  dir     = "~/code/app",
  command = "git switch -c {branch} 2>/dev/null || git switch {branch}",
}
```

Hand the issue to a coding agent. A placeholder set right against other quoted text makes one argument:

```lua
require("plugins.linear").setup{
  dir     = "~/code/app",
  command = "claude 'Work on Linear issue '{id}': '{title}",
}
```

`command` can also be a function that takes the issue and returns the text. Nothing is quoted for you then.

### Doing something else with a picked issue

`on_pick` replaces the window. It gets the issue and the action's context:

```lua
local linear = require("plugins.linear")

linear.setup{
  on_pick = function(issue, ctx)
    rex.log("info", "starting " .. issue.id .. " on " .. issue.branch)
    linear.open(issue, ctx)   -- what the plugin does when there is no on_pick
  end,
}
```

An issue is a table with `id`, `title`, `url`, `branch`, `state`, `state_type`, `priority`, `team` and `updated` (a date, `2026-12-09`).

The module also gives you what the actions are built from: `linear.issues()`, `linear.issue(id)`, `linear.start(id)` and `linear.open(issue, ctx)`.

## What it reads, writes and runs

- It sends requests to `api.linear.app` with your key. It reads the issues assigned to you. With `start` on, it changes the state of an issue you picked. It writes nothing else to Linear.
- It runs `curl`, the `key_command` you gave it, `security` to read the Keychain item on a Mac, and `open` or `xdg-open` for a link.
- It types `command` into the window it opens.

These run on the machine your configuration file is on.

## Where it works

Tested with Rex 1.0 on macOS. Nothing in it is specific to the Mac except the Keychain lookup, so Linux should work with `key_command` or `LINEAR_API_KEY`, but that has not been tried.

## License

MIT. This is a community plugin. It is not made or endorsed by Linear or by Superlogical.
