---
title: SCOREC filesystem
---

### Filesystem overview

| Location | Shared across machines? | Backed up? | Size | Use it for |
|---|---|---|---|---|
| Home directory (`~`, `/users/<username>`) | Yes | Yes | 10 GB per user to start | Almost everything: source code, builds, installations, simulation input and output |
| `/space/<username>` | No, each machine has its own | No | Small (it is the machine's local SSD) | Work that is too slow, or fails because of file locking, on the network-mounted home directory |

#### Home directory
Your home directory is the default place to work. It is the same on every SCOREC machine, and it is backed up regularly. Keep your source code, builds, installations, and simulation data here.

#### `/space`
`/space` is the local SSD of each machine. It is faster than the home directory, but:
- it is **not backed up**,
- it is **only visible on that one machine** (files in `/space` on one machine are not on any other machine),
- it is relatively small and shared by everyone who uses that machine.

The home directory is on a network filesystem, so heavy file access can be slow there, and some tools have trouble with its file locking. Use `/space` only if part of your workflow (for example, a large build or heavy file I/O) is too slow in your home directory, or runs into file locking problems there. Make your own folder for it instead of writing to `/space` directly:
```bash
mkdir -p /space/$USER
```
Copy anything you want to keep back to your home directory, since `/space` is not backed up.

#### `/lore` (removed)
SCOREC machines used to have a separate, larger `/lore/<username>` directory for installations and large files. It has been removed. If an older page in this documentation tells you to use `/lore/<username>`, use your home directory instead (or `/space/<username>` as described above).

### Need more space?
Every user starts with a 10 GB quota on the home directory. To see the 10 largest directories in your home directory, run:
```bash
du -h -x -d 1 ~ | sort -r -h | head -10
```
If you need more than 10 GB, talk to your advisor first. Once your advisor approves, create a ticket with SCOREC IT asking for a larger home directory quota. Say how much space you need and why, and mention that your advisor approved it.
