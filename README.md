# pkgarchiver

Archive packages from a third-party Arch repo and organize into a structure similar to [Arch Linux Archive](https://wiki.archlinux.org/title/Arch_Linux_Archive).
Designed to archive [archlinuxcn repo](https://github.com/archlinuxcn/repo), but should be able to adapt to other similar repos.

[中文 ArchWiki 页面：Arch Linux 中文社区仓库历史存档](https://wiki.archlinuxcn.org/wiki/Arch_Linux_中文社区仓库历史存档)

## I want to use the archive for [archlinuxcn] repo now!
You don't need my script. 
Just visit or put this in your pacman.conf with a date.
If you are located in North America, Europe, or elsewhere with a good Internet connection, you should use the direct route.
Otherwise, please test and choose one of the URLs for better connection.
```
[archlinuxcn]
# direct route, server in Canada
Server = https://archcn-archive.oldherl.one/repos/yyyy/mm/dd/$arch
# behind Cloudflare CDN
Server = https://archcn-archive-cf.oldherl.one/repos/yyyy/mm/dd/$arch
# via HE tunnel, IPv6 only
Server = https://archcn-archive-he.oldherl.one/repos/yyyy/mm/dd/$arch
# via Route64 tunnel, IPv6 only
Server = https://archcn-archive-r6.oldherl.one/repos/yyyy/mm/dd/$arch
```
Packages are saved once per day since 2026-04-09. Sorry, I can't travel back in time to save your packages!

You can also visit the above URLs with your browser.
In the `/packages` directory you can find packages grouped by their first character.

## Issues/PR Welcome!
My Python sucks. Please help me improve it. Thank you!

## Feature List / Work In Progress
* [x] Sync packages from upstream
* [x] Store and organize
* [ ] Retention. After a number of days, delete most packages but keep 1st day of every month to save storage.
* [ ] More robust on network errors and other

## Install
Only intended to work on Arch Linux.
Dependencies:
* pyalpm
* python-httpx

Edit the configuration file and put the script to the correct location. See the systemd unit files for details.

## License
GPLv3
