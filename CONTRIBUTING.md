# Contributing

kisslock is a small C program. Patches that keep it small are the ones that fit.

## Build

You need a C23 compiler, Make, `wayland-client`, `wayland-scanner`, `wayland-protocols`, `libxkbcommon`, and PAM.

```sh
make
```

Do not run `kisslock` against your real compositor while you are trying things. If the process dies
while the session is locked, the session may remain locked. Recovery depends on the compositor; use
its documented recovery method from another virtual terminal.

## Changes

Match the C that is already in `src/`. The build uses `-std=c23` and the warning flags in the
`Makefile`. A change should stay clean under `make`.

## Reports

When reporting a bug or requesting a feature, include the compositor, the config you used, and what
you expected the screen to do.
