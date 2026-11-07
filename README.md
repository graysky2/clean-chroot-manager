# clean-chroot-manager
Wrapper script to manage chroots when building packages under Arch Linux.

## Why use it?
Ccm provides several advantages over the standard arch-build scripts:
* Automatically manages a local repo so dependencies that you build are pulled transparently from that local repo.
* Automatically setups and uses distcc to speed up compilation (if enabled).

Managing a local repo is helpful if building a package that has a dependency that also has to be built (i.e. one that is not available from the Arch repos). Another key point of differentiation is that ccm can build packages using distcc.

For example, let's say that we want to build "bar" from the AUR. "Bar" has a build dependency of "foo" which is also in the AUR. Rather than first building "foo", then installing "foo", then building "bar", and finally removing "foo", the local repo will save a copy of foo.pkg.tar.xz which is indexed automatically therein. Pacman within the chroot is aware of the "foo" package thanks to the local repo. So, when the user tries to build "bar", pacman will silently grabs foo.pkg.tar.xz from the local repo as any other dependency.

## Download
AUR Package: https://aur.archlinux.org/packages/clean-chroot-manager

## Demo
Here's a short video showing how ccm can be used to build two packages at the same time.

https://github.com/user-attachments/assets/7c725c66-666d-49b1-9b5a-f329378a5f2e

## Setup
`$XDG_CONFIG_HOME/clean-chroot-manager.conf` will be created on the first invocation of ccm and contains all user managed settings. Edit this file prior to running ccm a second time. Run ccm as your regular user, never as root or through sudo. ccm calls sudo itself for the steps that need root: creating, updating, building in and nuking the chroot, and editing files inside it. The user running ccm therefore needs sudo rights.

## Options
| Command | Description |
| :---: | --- |
| a | Add packages in current dir to the local repo, or only the package files given as arguments. |
| c | Create the chroot. |
| cd | Create the chroot with distcc enabled (if you do not want to set up in the config file). |
| `<n>` | Switch the active build slot to slot n |
| l | List the contents of the local repo (i.e. the packages you built to date). |
| N | Nuke the chroot and the external repo (if defined). |
| C | Re-run the `check()` function of a previously built package, reusing its existing `src/` tree. The equivalent of `makepkg -ef` in the chroot. |
| n | Nuke the active chroot slot (delete it and everything under it). |
| p | Preview settings. Show some bits about the chroot itself. |
| R | Repackage the current package if built. The equivalent of `makepkg -sR` in the chroot. |
| s | Run makepkg in build mode under the chroot. The equivalent of `makepkg -s` in the chroot. Optionally supply one or more pre-built package paths as additional arguments to install into the chroot before building. |
| S | Run makepkg in build mode under the chroot without first cleaning it. Useful for rebuilds without dirtying the pristine chroot or when building packages with many of the same deps. Accepts the same optional package arguments as `s`. |
| t | Toggle [core-testing]/[extra-testing] (and [multilib-testing] if [multilib] is enabled) on/off in the chroot and update packages accordingly (upgrade or downgrade). |
| u | Update the packages inside the chroot. The equivalent of `pacman -Syu` in the chroot. |

## Example Usage
Create a gcchroot under the path defined in the aforementioned config file:
```
$ ccm c
```

Attempt to build the package in the gcchroot. If successful, the package will be added to a local repo so that it will be available for use as a dependency for building other packages:
```
 $ cd /path/to/PKGBUILD
 $ ccm s
```

Build with one or more pre-built packages installed into the chroot first (useful for AUR dependencies not yet in the local repo):
```
 $ ccm s /scratch/foo-1.0-1-x86_64.pkg.tar.zst
 $ ccm s /scratch/foo-1.0-1-x86_64.pkg.tar.zst /scratch/bar-2.1-1-x86_64.pkg.tar.zst
```

List out the contents of the chroot's local repo assuming something has been built. Useful to see what is present:
```
 $ ccm l
```
Deletes everything under the top level of the chroot effectively removing it from the system:
```
 $ ccm n
```

Create a second build slot and switch between them:
```
$ ccm c        # creates slot 2, switches to it automatically
$ ccm 1        # switch back to slot 1
$ ccm 2        # switch to slot 2
$ ccm p        # preview state of all slots
```

## Tips
* Earlier versions of ccm had to be run through sudo. Drop any alias like `alias ccm='sudo ccm'` since ccm now refuses to run as root. A sudoers rule that only allowed `/usr/bin/ccm` no longer works either; the user needs regular sudo rights. ccm also honors `XDG_CONFIG_HOME` now, so if yours is not `~/.config`, move `clean-chroot-manager.conf` and `ccm.slot` there.
* ccm asks for your sudo password when it creates, updates or nukes a chroot, toggles [*-testing], or starts a build. Avoid NOPASSWD rules for the tools ccm runs through sudo (`mkarchroot`, `arch-nspawn`, `makechrootpkg`, `rm` and others): they can modify any file on the system, so such a rule amounts to passwordless root.
* If you have multiple PCs on your LAN, consider having them help you compile via distcc which is supported within ccm. See `$XDG_CONFIG_HOME/clean-chroot-manager.conf` for setup instructions.
* To maintain multiple independent build environments (e.g. one with [testing] enabled and one without or simply building two packages at the same time), set `MAX_ROOTS=2` or higher in the config file. If `REPO` is defined, all slots share that single local repo; otherwise each slot keeps its own internal repo inside its chroot. Use `ccm <n>` to switch between them and `ccm p` to see the state of each. Note that on a tmpfs, slots cleared by a reboot will be detected automatically and the active slot will reset to the lowest one still present.
* If your machine has lots of memory, consider locating the chroot to tmpfs to avoid disk usage/minimize access times. One way is to simply define a directory to mount as tmpfs like so in `/etc/fstab`:

`tmpfs /scratch tmpfs nodev,size=20G 0 0`

In order to have the expected `CHROOTPATH` directory created, we can use a systemd tmpfile like so:
```
/etc/tmpfiles.d/ccm_dirs.conf
d /scratch/.chroot 0750 foo users -
```

Note that this is only needed if the location of the chroot are on a volatile filesystem like tmpfs.
