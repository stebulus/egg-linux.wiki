## Milestone: [egg 0.1](https://github.com/stebulus/egg-linux/milestone/1)

Goal: build on current versions of a representative sample of mainstream Linux distributions.

Meaning of "mainstream", and rationale:
* fairly widely used, so interested users have a good chance of running one of them;
* vanilla, i.e., with GNU libc and GNU userland, so Egg has the best chance of building.

Here's a representative sample of such distributions:
* Arch
* CentOS
* Debian
* Gentoo
* ~[Knoppix](https://github.com/stebulus/egg-linux/issues/15)~
* Mageia
* OpenSUSE
* Slackware
* Ubuntu

I chose this list by eyeballing [this diagram on Wikipedia](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg).  (This method is biased toward distributions that have spawned a lot of variants, rather than ones that are widely used as such.)

Current status, from [build reports](https://github.com/stebulus/egg-linux-build-reports):
```
$ ./sql report <<< "select result_checksum, date, report, build_machine_release from build where egg_linux_commit = 'dcd01056ba0423a67c2de98ddd9d0f9282c04c45' order by build_machine_release;"
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba        2019-06-04        report/38       Arch Linux
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba        2019-06-05        report/40       CentOS Linux release 7.4.1708 (Core) 
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba        2019-06-05        report/39       Debian GNU/Linux 9.9 (stretch)
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba        2019-06-04        report/37       Ubuntu 14.04.5 LTS
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba        2019-06-05        report/41       openSUSE Leap 15.0
```
