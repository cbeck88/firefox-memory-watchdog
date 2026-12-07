# Firefox memory watchdog

`firefox-memory-watchdog` kills the largest Firefox tab processes when Firefox
nears the memory limit of its control group (cgroup). The rest of the browser
keeps working, and you reload the killed tabs to restore them.

## The problem that the watchdog solves

When Firefox runs in a systemd scope with a `MemoryHigh` limit, the kernel
throttles every process in the scope after the scope reaches the limit. If the
scope's swap allowance is also full, the kernel has little left to reclaim, and
all Firefox processes stall together. The symptoms are the following:

- Every Firefox process shows about 100% CPU.
- Firefox stops responding.
- The system load average climbs, even when the machine has free memory.

The watchdog frees memory before the scope reaches the limit, so you lose a few
tabs instead of the whole browser.

## How the watchdog works

Every 15 seconds, the watchdog does the following for each Firefox scope:

1. Reads the scope's `memory.high` limit and the `anon` value from the scope's
   `memory.stat` file. Tab heaps are anonymous memory.
1. If anonymous memory is at or over 90% of the limit, kills the largest tab
   process with `SIGKILL`, and then waits one second.
1. Repeats the previous step until anonymous memory is under 70% of the limit,
   or until it has killed 10 processes.
1. Sends a desktop notification that states how many processes it killed.

The watchdog selects processes by name. It kills only processes named
`Isolated Web Co` or `Web Content`, which are the names of Firefox's web content
processes. It doesn't kill the main `firefox` process, the `WebExtensions`
process that runs your extensions, or the `Privileged Cont` process. The size of
a process is its resident anonymous memory plus its swap, from the `RssAnon` and
`VmSwap` lines of `/proc/PID/status`.

Firefox treats a killed tab process as a crashed tab. To restore the tab, reload
it.

## Requirements

The watchdog needs the following:

- Linux with cgroup v2 and a systemd user session.
- Firefox installed as a snap. The watchdog looks for scopes named
  `snap.firefox.firefox-*.scope`. If your Firefox runs in a scope with another
  name, change the path in the `check_all` function.
- A `MemoryHigh` limit on the Firefox scope. Without a limit, the watchdog does
  nothing.
- Optional: `notify-send`, for the desktop notification.

The watchdog is tested on Ubuntu 24.04 with systemd 255 and the Firefox 160
snap. It isn't tested with other Firefox packages.

## Set a memory limit for Firefox

If your Firefox scope already has a `MemoryHigh` limit, skip this procedure.

1. Copy the example drop-in file to your systemd user configuration:

   ```bash
   install -D -m 644 memory.conf ~/.config/systemd/user/snap.firefox.firefox-.scope.d/memory.conf
   ```

   The directory name ends in `-.scope.d`, so the drop-in applies to every scope
   whose name starts with `snap.firefox.firefox-`.

1. In the copied file, change the values to suit your machine:

   - `MemoryHigh`: the soft limit. The kernel throttles Firefox at this value.
     The watchdog's thresholds are percentages of this value.
   - `MemoryMax`: the hard limit. The kernel's out-of-memory killer acts on
     Firefox at this value.
   - `MemorySwapMax`: the most swap that Firefox can use.

1. Reload the systemd user configuration:

   ```bash
   systemctl --user daemon-reload
   ```

1. Restart Firefox.

1. Check that the running scope has the limit:

   ```bash
   systemctl --user show 'snap.firefox.firefox-*.scope' -p MemoryHigh
   ```

   The output is the limit in bytes, for example `MemoryHigh=32212254720`.

## Install the watchdog

1. Copy the script and the service unit into your home directory:

   ```bash
   install -D -m 755 firefox-memory-watchdog ~/.local/bin/firefox-memory-watchdog
   install -D -m 644 firefox-memory-watchdog.service ~/.config/systemd/user/firefox-memory-watchdog.service
   ```

   The service unit runs the script from `~/.local/bin`.

1. Enable and start the service:

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now firefox-memory-watchdog.service
   ```

1. Check that the service is running:

   ```bash
   systemctl --user status firefox-memory-watchdog.service
   ```

The service starts when you log in. You don't need to restart it when you
restart Firefox.

## Preview what the watchdog kills

To list the processes that the watchdog selects, without killing them, set
`DRY_RUN=1` and lower the thresholds:

```bash
DRY_RUN=1 START_PCT=1 STOP_PCT=0 MAX_KILLS=5 ~/.local/bin/firefox-memory-watchdog
```

The output lists the five largest tab processes:

```text
Firefox tab memory is 13143 MiB, limit 30720 MiB: freeing down to 0 MiB.
Would kill tab process 904580 (1026 MiB).
Would kill tab process 3001615 (916 MiB).
...
```

Without the `--watch` option, the script checks one time and exits.

## Change the thresholds

The script reads the following environment variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `START_PCT` | `90` | Start killing when tab memory reaches this percentage of `MemoryHigh`. |
| `STOP_PCT` | `70` | Stop killing when tab memory falls under this percentage. |
| `MAX_KILLS` | `10` | The most processes to kill in one pass. |
| `INTERVAL` | `15` | Seconds between checks with the `--watch` option. |
| `DRY_RUN` | `0` | Set to `1` to print the processes instead of killing them. |

To change a value for the service, do the following:

1. Open a drop-in file for the service:

   ```bash
   systemctl --user edit firefox-memory-watchdog.service
   ```

1. Add the variables, and then save the file:

   ```ini
   [Service]
   Environment=START_PCT=85 STOP_PCT=60
   ```

1. Restart the service:

   ```bash
   systemctl --user restart firefox-memory-watchdog.service
   ```

## View what the watchdog killed

The service logs each kill to the systemd journal. To read the log, use
`journalctl`:

```bash
journalctl --user -u firefox-memory-watchdog.service
```

## Uninstall the watchdog

Stop the service, and then remove the two files:

```bash
systemctl --user disable --now firefox-memory-watchdog.service
rm ~/.local/bin/firefox-memory-watchdog ~/.config/systemd/user/firefox-memory-watchdog.service
systemctl --user daemon-reload
```

## Limitations

- One process can host several tabs of the same site, so one kill can take down
  more than one tab.
- Text that you typed into a killed tab and didn't save can be lost.
- The watchdog can't tell which sites a process hosts, and it can't tell which
  tab you're using. It chooses by size only. To choose by site yourself, open
  `about:processes` in Firefox.
- A site that needs a lot of memory grows back to the same size after you reload
  it.
- The watchdog frees memory only from tab processes. If another Firefox process
  holds the memory, for example the extensions process, the watchdog can't
  prevent the stall.
