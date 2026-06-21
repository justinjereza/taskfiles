Taskfiles
=========

Taskfiles for use with [Task](https://taskfile.dev/).

This has dependencies like Containerfiles that are not included in this
repository.

Additional `podman build` flags can be specified by setting the
`PODMAN_BUILD_FLAGS` environment variable.

Known Issues
------------

There is a race condition between when `tmux:spawn:btop` and
`tmux:spawn:twiddlebits` are executed. If the latter executes first, the former
will kill the pane of the latter when it runs.

There is a TOCTOU bug when spawning tmux panes in the same window. When both
are started at approximately the same time, the `HAS_WINDOW` state may be
invalid when they start executing.
