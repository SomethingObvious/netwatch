# Netwatch

A small desktop board for Windows that tells you whether your internet has been dropping packets badly enough in the last hour to be worth restarting the router.

![The board when the line is fine, worth watching, and due for a reset](assets/board.png)

Twice a second it sends a tiny DNS lookup to 1.1.1.1 and 8.8.8.8, and once a second it pings your router. The lookups go over UDP like game traffic, because pings get throttled on their own. A minute counts as bad when both hosts missed lookups in it and the two together missed five, which is what a burst of a couple of seconds does to a game. The board says RESET after five bad minutes within 15, since a line that stutters now and then is still playable. When the router answers and the internet does not, the loss is past the router.

The top row is the verdict, from CLEAN and FINE through WATCH to RESET, then RECOVERY once it has been quiet for a while. Under it are the loss over 5 minutes, the ping to the internet and to the router, and the bad minutes this hour. The bottom strip is the hour, one cell per minute.

There are also rows for the PC itself, with download and upload speed, CPU and RAM, and GPU and battery, all off until you turn them on. GPU reads the same as Task Manager.

It sits on the desktop under your windows, so it never covers a game, and uses well under 1 MB of memory and 460 bytes a second. The GPU row costs another 4 MB or so, because Windows' counters for it are fairly heavy.

Click the board, or open Netwatch again while it is running, for the settings. They cover what counts as bad and what the board shows, and Clear the Hour is there for after a restart. Drag the board to move it.

## Building

It needs Rust and nothing else, because it calls Win32 directly.

```
cargo build --release
```

That gives you `target\release\netwatch.exe`, which keeps its settings in `%LOCALAPPDATA%\Netwatch`. Netwatch does not fix the connection. It only tells you when a restart is worth a try.
