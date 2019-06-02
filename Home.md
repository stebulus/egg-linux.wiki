## Milestone: [egg 0.1](https://github.com/stebulus/egg-linux/milestone/1)

Goal: build on current versions of a representative sample of mainstream Linux distributions.

Meaning of "mainstream", and rationale:
* fairly widely used, so interested users have a good chance of running one of them;
* vanilla, i.e., with GNU libc and GNU userland, so Egg has the best chance of building.

Here's a representative sample of such distributions:
* Arch
* CentOS
* Debian
* [Gentoo](https://github.com/stebulus/egg-linux/issues/17)
* ~[Knoppix](https://github.com/stebulus/egg-linux/issues/15)~
* [Mageia](https://github.com/stebulus/egg-linux/issues/18)
* OpenSUSE
* [Slackware](https://github.com/stebulus/egg-linux/issues/16)
* Ubuntu

I chose this list by eyeballing [this diagram on Wikipedia](https://upload.wikimedia.org/wikipedia/commons/1/1b/Linux_Distribution_Timeline.svg).  (This method is biased toward distributions that have spawned a lot of variants, rather than ones that are widely used as such.)

Current status:
```
$ python example.py . b6604475c2d77a5c06dda6c4f0e95e36c872bd3e |sort -k4,4
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./16 Arch Linux
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./18 Arch Linux
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./19 CentOS Linux release 7.4.1708 (Core)
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-24 ./22 Debian GNU/Linux 9.9 (stretch)
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./21 Egg Linux 3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./20 openSUSE Leap 15.0
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-23 ./17 Ubuntu 14.04.5 LTS
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-24 ./23 Ubuntu 18.04.2 LTS
```
(See [build reports](https://github.com/stebulus/egg-linux-build-reports) for more.)
