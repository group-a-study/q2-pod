Test build of Q2 Pod 1.9.7 from `test-1.9` (24187d28), built 2026-11-30. Not an official release; those are at https://github.com/DiamondBond/q2-pod/releases.

- **update.tar**: iPod edition, V029i (About shows 1.9.7 Pod dev 81)
- No Legacy edition: test builds are iPod only.

**Install:** on a Q2 already running a test build from this fork, **System settings → System Update → Network Update**. Otherwise copy `update.tar` to the root of the card, then **TF card update**. Each test build installs over any other build.

Network Update in these builds fetches this fork's releases (group-a-study/q2-pod), not DiamondBond's.

The App Store lists these apps first, ahead of Q2 Pod's own list: group-a-study/q2-deezer Deezer, group-a-study/q2-soulseek Soulseek, group-a-study/q2-filebrowser File Browser, group-a-study/q2-airplay AirPlay, group-a-study/q2-applemusic Apple Music, group-a-study/q2-bandcamp Bandcamp.

The App Store lists no games.

**Changes not yet in DiamondBond/q2-pod main:**
- ipod: the unit tests know Classic's dots at the foot (fork-only) (24187d28)
- apps: Add an App on the App Store's Apps tab, from a phone (fork-only) (f5daa303)
- classic: Now Playing's art upright over its reflection, and the flip lands on it (fork-only) (316d172a)
- now playing: the AirPlay button back on the icon row, Classic's row as dev77 (fork-only) (32e343fb)
- test: the emulator suite knows the fork's Cover Flow, still Home art and letters (fork-only) (a3508e7b)
- library: a list with no row text is judged with one read (fork-only) (d765a225)
- library: letters judge a list's order with one read of its rows (fork-only) (3b354a9d)
- apps: the App Store reads Add an App's my-sources.list after the card's own (fork-only) (5ddfceb9)
- coverflow: the far covers' host test knows the themes' thumb is off (fork-only) (42abe713)
- coverflow: the wheel a tick a cover again (fork-only) (ca178b2e)
- ipod: the unit tests know Minimal's dots under the bar (fork-only) (02a848c1)
- library: letters as an iPod classic's in lists in name order, held under the finger (fork-only) (2211d3d8)
- ipod: Minimal's page dots under the progress bar, between the times (fork-only) (f14bc145)
- home: Split's art stays still (fork-only) (3baf4f1f)
- library: an artist's albums show every spelling of its name (fork-only) (d477672d)
- coverflow: a playlist kept as an album shows the playlist's cover (fork-only) (9385abc7)
- apps: the build's own apps first (--extra-app), and no games (--no-store-games) (fork-only) (47d3cfb9)
- dev: no debug logs in --dev builds (fork-only) (caa8c8ee)
- lyrics: a swipe off the lyrics page drops the hold (fork-only) (20cbe9ad)
- lyrics: Inter Display ExtraBold on the lyrics page (fork-only) (bdd19149)

**SHA-256:**
```
d8b4c476ffb64c870fb5c2376d925fa6562a1e97453722cd9219a7bdec531423  update.tar
```
