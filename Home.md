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
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-03 ./33 CentOS Linux release 7.4.1708 (Core)
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-03 ./31 Debian GNU/Linux 9.9 (stretch)
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-02 ./29 Gentoo Base System release 2.6
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-02 ./28 Mageia 6
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-03 ./30 openSUSE Leap 15.0
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-29 ./27 Slackware 14.2
77b5b291dd004a9fda8f5868959abad83a9316c97a7f55525b347857392c6803 2019-05-26 ./26 Slackware 14.2
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-25 ./24 Ubuntu 14.04.5 LTS
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-05-26 ./25 Ubuntu 14.04.5 LTS
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-03 ./34 Ubuntu 14.04.5 LTS
3d4fc36ef39dfb98522114922115718f4fd2fcb6f20d7382e882534f54ea42ba 2019-06-03 ./32 Ubuntu 18.04.2 LTS
```
The Slackware 14.2 that matches the rest was `x86_64`, like the other working build machines;
the Slackware 14.2 that has different output is `i686`.
For egg 0.1 I'm willing to accept that only `x86_64` build machines work.

The current blocker is [issue 26](https://github.com/stebulus/egg-linux/issues/26), afflicting Arch Linux.