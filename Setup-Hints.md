This page is to document some hints about the chroot environment. The scripts that all the various people have written and touched over the years are useful in creating and maintaining a dgamelaunch environment, but to be honest it's more helpful to understand exactly what is required for its basic functionality.

Reading the scripts, reading the dgamelaunch source code if you know (or can work your way through) C, and reading the public documentation from various sources is enough to get you going, but I hope this repository can contribute some previously-undocumented requirements and precise instructions for setting up NetHack and Crawl in dgamelaunch on a Debian system.

# Organization
My chroot is structured loosely in the same way as a real root in the standard POSIX filesystem hierarchy. This makes installing and configuring games pretty easy, and it made troubleshooting missing locale-archive file easy also, so I recommend it.

The entirety of each directory and its contents is owned by `root:root`, with two exceptions. Each `/var` and `/mail` are owned by `games:games`. This is necessary for games launched inside dgamelaunch to function correctly, because dgamelaunch drops root privileges to this user/group by default.

```
/opt/dgamelaunch/    
  |-- bin/
  |-- dev/urandom
  |       Created by dgl-create-chroot (or install-dgl-nh500). To create it by
  |       hand, use    cd /<chroot>/dev && mknod urandom c 1 9
  |-- etc/
  |     | Static files for dgamelaunch and the chroot's fake system, except
  |     | for game files.
  |     |-- menu/
  |             Location for menu files
  |-- lib/<arch>/
  |-- lib64/
  |       Locations for irreplaceable libraries needed by games trapped inside
  |       the chroot. Normally copied by one of the scripts, but could be
  |       copied by hand in a pinch.
  |-- mail/ (games:games)
  |       Used by games and dgamelaunch for user mail.
  |-- opt/
  |     |-- <game2>/ e.g. nh500/
  |     |-- <game2>/ e.g. dcss0341/
  |             ... Etcetera. Location for static game files, instead of etc/
  |             That keeps /etc/ clean for just dgamelaunch and chroot-system
  |             configuration. I use <abbrev><version>/ as a shortname and
  |             for all game-related directories, to keep it easy, but will
  |             mostly just refer to these directories as <game> or <gameN>.
  |-- usr/
  |     |-- lib/locale/locale-archive
  |     |       Necessary for certain characters to display correctly in Crawl,
  |     |       and Angband. Maybe NetHack and other games too...
  |     |-- share/terminfo/*
  |             Copied by "terminfo junk" section of dgl-create-chroot.
  |             To be honest, I don't understand low level terminfo junk,
  |             so I don't know why it's necessary or what it does.
  |             Same goes for the locale-archive trick; trial and error.
  |-- var/
        |-- inprogress/<game>/
        |-- userdata/<user>/
        |       Including var/ itself, these are locations for variable/runtime
        |       files used by dgamelaunch itself.
        |-- opt/<game>/
        |       Locations for variable/runtime game data.
        |-- opt/<game-abbrev>-common/
                Locations for variable game data common across all versions of
                a particular game -- crawl log file for example logs the version
                already, so separating these is unnecessary. I have dcss-common/
```