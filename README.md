# muvizar

muvizar: a Node.js mail queue monitor that reads alert limits from a config file.

## When to use it

Use it when your application hands messages to a local server and you need to know they are actually leaving. A blocked address, an expired password or a remote outage can leave thousands of them parked. The application does not notice. You find out from an annoyed customer.

This page goes through the three jobs people do most: look now, alert automatically and dig into a backlog.

## Install

Put the one file `muvizar` on your path and set it executable. A build from source is the other option.

## Look now

```bash
muvizar
```

## Alert from a scheduler

The command stays silent unless a limit is crossed, which suits a timed job:

```bash
muvizar --quiet || notify-team "outgoing messages are stuck"
```

## Dig into a backlog

```bash
muvizar --by-domain --limit 10
```

## Options

Defaults go in `.muvizarrc`.

- `--max-age T` how long the oldest message may wait.
- `--max-count N` how many may wait at once.
- `--by-domain` groups the backlog by recipient domain.
- `--quiet` prints only when something is wrong.
- `--batch-size N` reads at most 4096 items per pass.
- `--timeout N` gives up after 10 seconds.
- `--port N` uses local port 7495.

## Exit codes

| Code | What to do |
|---|---|
| 0 | ok, nothing |
| 1 | problems found, investigate |
| 5 | bad input, fix the options |

## Example

```
domain               waiting  oldest  last error
partner.example.test     911     41m  450 rate limited
other.example.test         3      1m  -
TOTAL                    914     41m  ALERT
```

Nearly the whole pile belongs to one destination that is slowing you down. The fix is to send to them more gently, not to restart your own server.

## Limitations

The view ends at your machine's door. Delivery to an inbox, filtering as junk and bounces that arrive later are outside what it can observe.

It takes no action on messages. Flushing or removing them belongs to the server's own tools, and removing is hard to undo.

Limits need tuning. A newsletter going out will look like a jam if the count limit is set for ordinary traffic, so consider a higher value during planned sends, or rely on age, which rises only when things stop moving. Permission to read the waiting area is required, and without it you get a problem report instead of numbers. Run it on each server that sends, because one healthy host says nothing about its neighbour. Big backlogs are read in groups.

Organisations depending upon automated correspondence generally document an escalation procedure accompanying every alert. Identifying the responsible administrator, the acceptable interval and the permitted remediation beforehand prevents improvised intervention during an incident. Particularly where notifications carry contractual or regulatory significance, preserving successive reports establishes evidence regarding when delays commenced and when ordinary delivery resumed. Periodically reconsidering configured thresholds additionally accommodates expanding volumes, newly introduced applications and altered sending arrangements, ensuring that warnings continue to represent genuine deterioration instead of routine variation.

A short note beside each limit, saying why it was chosen, helps the next person change it with care. Look at those notes again after any big change in how much the application sends, and adjust them before the alerts start to feel like noise. A limit that everyone trusts is worth far more than a strict one that gets muted.

Rehearse the alert once on purpose, so you know the message reaches somebody who can act.
