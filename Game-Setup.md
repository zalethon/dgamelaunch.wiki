This page is to document some hints about the chroot environment. The scripts that all the various people have written and touched over the years are useful in creating and maintaining a dgamelaunch environment, but to be honest it's more helpful to understand exactly what is required for its basic functionality.

Reading the scripts, reading the dgamelaunch source code if you know (or can work your way through) C, and reading the public documentation from various sources is enough to get you going, but I hope this repository can contribute some previously-undocumented requirements and precise instructions for setting up NetHack and Crawl in dgamelaunch on a Debian system.

# General Tips
* There _must_ be a file called "dgamelaunch" at the root of your chroot for shmem to work correctly and allow for shared games.
* Adding a file owned by games:games to the root of your chroot called `dgldebug.log` will let dgl actually write to dgldebug.log
* When building the chroot, and installing and testing games there, it's
tempting to run as root instead of using `sudo` all the time -- don't do it.
The primary reason for my recommendation against is that if you chroot as root,
all the programs you run are run as root instead of (evidently) dropping
privileges to the sudoer user... and this actually breaks NetHack. You get
segfaults from getmailstatus().

# Game setup
## All Games
dgamelaunch is relatively-fragile, and not that good about reporting its errors.
* always chown variable data dirs to  games:games  (good reason to keep them in  /var )
* Make sure `inprogressdir` and `ttyrecdir` exist
* Make sure all game definitions in dgamelaunch.conf have valid settings

## NetHack 5.0.0
### Notes
* If you build NetHack in an environment that contains `/usr/bin/gdb`, you will
have to modify your `sysconf` file to comment out a line and 0 out another:
```bash
#GDBPATH=/usr/bin/gdb
GREPPATH=/bin/grep
# Values are priorities: 0 - do not use this method, 1 - low priority,
# 2 - high priority.  Non-zero priority methods are tried in order.
PANICTRACE_GDB=0
PANICTRACE_LIBC=2
```
* If you're getting a crash on startup and you see "getmailstatus" as one of the function calls, that was happening for me when I ran `chroot . <nethack>` while I was already root. Try it from a normal user account.
### dgamelaunch.conf entry
```
DEFINE {
  game_path = "/bin/nh500"
  game_name = "NetHack 5.0.0 (curses)"
  short_name = "nh500curses"
  game_args = "/bin/nh500", "-u", "%n", "-wcurses"
  spooldir = "/mail/"
  rc_template = "/etc/dgl-default-rcfile.nh500"
  rc_fmt = "%ruserdata/%n/%n.nh500rc"
  inprogressdir = "%rinprogress/nh500curses/"
  ttyrecdir = "%ruserdata/%n/ttyrec/"
  commands = cp "/var/nh500/save/%u%n.gz" "/var/nh500/save/%u%n.gz.bak",
             setenv "NETHACKOPTIONS" "@%ruserdata/%n/%n.nh500rc",
             setenv "MAIL" "/mail/%n",
             setenv "SIMPLEMAIL" "1",
             unlink "/mail/%n"
}
```
## Dungeon Crawl Stone Soup 0.34.1
### Notes
* You might want to check out the supplied install instructions, the .h files, etc, for extra configuration.
* Explore mode is not disabled by USE_DGAMELAUNCH -- you'd have to do that yourself by modifying the source.

### Configuration
```bash
make prefix=/ DESTDIR=/srv/dgamelaunch DATADIR=/etc/dcss0341 \
     SHAREDDIR=/var/dcss-common SAVEDIR=/var/dcss0341 USE_DGAMELAUNCH=1 install
```
### dgamelaunch.conf
```
# Defining DCSS
DEFINE {
  game_path = "/bin/crawl"
  game_name = "Dungeon Crawl Stone Soup 0.34.1"
  short_name = "dcss0341"
  game_args = "/bin/crawl", "-name", "%n",
                            "-dir", "/var/opt/dcss0341/saves",
                            "-morgue", "/var/opt/dcss0341/morgue"
  spooldir = "/mail/"
  rc_template = "/etc/dcss0341/settings/init.txt"
  rc_fmt = "%ruserdata/%n/%n.dcss0341rc"
  inprogressdir = "%rinprogress/dcss0341/"
  ttyrecdir = "%ruserdata/%n/ttyrec/"
  commands = setenv "CRAWL_RC" "@%ruserdata/%n/%n.dcss0341rc",
             setenv "MAIL" "/mail/%n",
             setenv "SIMPLEMAIL" "1",
             unlink "/mail/%n"
}
```
```
DEFINE {
  game_path = "/bin/crawl"
  game_name = "Dungeon Crawl Stone Soup 0.34.1 Sprint"
  short_name = "dcss0341sprint"
  game_args = "/bin/crawl", "-name", "%n",
                            "-dir", "/var/opt/dcss0341/saves",
                            "-morgue", "/var/opt/dcss0341/morgue",
                            "-sprint"
  spooldir = "/mail/"
  rc_template = "/etc/dcss0341/settings/init.txt"
  rc_fmt = "%ruserdata/%n/%n.dcss0341rc"
  inprogressdir = "%rinprogress/dcss0341sprint/"
  ttyrecdir = "%ruserdata/%n/ttyrec/"
  commands = setenv "CRAWL_RC" "@%ruserdata/%n/%n.dcss0341rc",
             setenv "MAIL" "/mail/%n",
             setenv "SIMPLEMAIL" "1",
             unlink "/mail/%n"
}
```
## Angband 4.2.6
### Notes:
* Haven't figured out if there's anything like an 'RC file'; I was just excited to get it working
* Angband might (or might not) be insecure
### Configuration
```bash
./configure --prefix=/. --bindir=/bin --sysconfdir=/opt/ang426 \
            --datarootdir=/var/opt/ang426 --localstatedir=/var/opt/ang426 \
            --without-x --disable-x11 --with-gamedata-in-lib --disable-borg \
            --enable-stats --with-private-dirs
make DESTDIR=/srv/dgamelaunch install
```
### dgamelaunch.conf
```
DEFINE {
  game_path = "/bin/angband"
  game_name = "Angband"
  short_name = "ang426"
  game_args = "/bin/angband",
	"-duser=/var/userdata/%n/ang426",
        "-dsave=/var/userdata/%n/ang426/save",
	"-dpanic=/var/userdata/%n/ang426/panic",
	"-darchive=/var/userdata/%n/ang426/archive",
	"-dscores=/var/opt/angband-common/scores"
  inprogressdir = "%rinprogress/ang426/"
  ttyrecdir = "%ruserdata/%n/ttyrec/"

# Organization
My chroot is structured loosely in the same way as a real root in the standard POSIX filesystem hierarchy. This makes installing and configuring games pretty easy, and it made troubleshooting missing locale-archive file easy also, so I recommend it.

See [In Depth Chroot](in-depth-chroot) for more...
```