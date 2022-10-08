**UPDATE:** The [ConPTY][conpty] support was added on master now, you can download a precompiled binary for win10 (1809 or later) from the recent actions build. For windows version under win10 1809, you can still use the instructions bellow to build ttyd with MSYS2.

--------------------

ttyd can be built with [MSYS2](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip) on windows. The build instructions is removed from the master branch, please refer to the old release: https://github.com/tsl0922/ttyd/tree/1.5.2/msys2.

> **NOTE:** Native windows console programs may not work correctly due to [pty incompatibility issues](https://github.com/mintty/mintty/blob/master/wiki/Tips.md#inputoutput-interaction-with-alien-programs).
 As a workaround, you can use [winpty](https://github.com/rprichard/winpty) as a wrapper to invoke the windows program, eg: `ttyd winpty cmd`.

--------------------

~~Eventually, ttyd will support the native [ConPTY][conpty] API on windows 10 ([#101](https://github.com/tsl0922/ttyd/issues/101#issuecomment-413773564)).~~

[conpty]: https://blogs.msdn.microsoft.com/commandline/2018/08/02/windows-command-line-introducing-the-windows-pseudo-console-conpty/