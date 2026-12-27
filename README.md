# LE Failover Monitor

![LE Failover Monitor Stats: uptime strip of every worker, response times, machine load and the list of changes (lab copy, invented data)](assets/le-failover-monitor-stats.png)

I run the same applications on two machines, a main one and a backup, and this page tells me whether the backup would really take over.

A backup that nobody watches can be broken, out of date or started in the wrong mode for weeks, and you find out only when the main machine fails. LE Failover Monitor shows for every pair whether the backup runs, how old its data are, and whether it is the one doing the work right now. It only looks: there is no button that would start, stop or change anything on either machine.

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it is in daily use on my own servers.

## Tech stack

| Layer | Technologies |
|---|---|
| Service | Python |
| Storage | SQLite |
| Page | HTML, CSS and JavaScript, SVG charts |

## What each pair does together

The table says for each pair what it does, how the last run ended and when, and how much processor and memory it takes on both sides. A pair is OK, late or in error. When the backup is carrying the application, it has its own mark, so you cannot miss it.

## Activity and processor load

Below the table you see both machines side by side. Everything that happened is written in the activity list. And when a machine is busier than it should be, the processor panel shows which programs are behind it, by average and by highest load, together with the biggest peaks of the whole machine.

<img src="assets/le-failover-monitor-both-machines.png" width="620" alt="Main and backup machine side by side: processor, memory, disk, network and the processor over the last day (lab copy, invented data)">

<img src="assets/le-failover-monitor-load.png" width="620" alt="Processor load of the backup machine by program, average and highest, with the biggest peaks (lab copy, invented data)">

## Workers

![LE Failover Monitor Workers: nine backup workers with mode, last data, takeover and history, one opened with its parts and charts (lab copy, invented data)](assets/le-failover-monitor-workers.png)

**Workers** is the list of all backup workers: status, mode, last data, takeover, how the main side is doing, processor, memory, a strip of uptime and the parts each one is made of.

A process that runs but has old data is not "up", it is shown as stale. You can sort by any column and show only the problems. A click on a row opens the processor and memory charts and the latest changes.

## Stats

Here you look back, over the last hour, 6 hours, 24 hours or 7 days. **Stats** gives you the uptime of all workers in one number and a status strip for each of them, how many takeovers there were and how long they lasted, the restarts, and how fast each endpoint answered: the median, the 95th percentile and how often it succeeded. Charts show the load and the network of the backup machine.

A table lists every change and how long it lasted.

## Alerts

Nobody has to sit in front of this page and wait for something to break. An alert comes when something is broken and also when the backup is carrying an application.

---
Private code: [le-failover-monitor](https://github.com/logicencoder/le-failover-monitor)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
