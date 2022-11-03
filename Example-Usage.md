<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Basic Usage](#basic-usage)
- [Docker image](#docker-image)

<!-- markdown-toc end -->
# Basic Usage

ttyd starts web server at port `7681` by default, you can use the `-p` option to change it, the `command` will be started with `arguments` as options. For example, run:

```bash
ttyd -p 8080 bash
```
Then open <http://localhost:8080> with a browser, you will get a bash shell with debug mode enabled.

**More Examples:**

- If you want to login with your system accounts on the web browser, run `ttyd login`.
- You can even run a none shell command like vim, try: `ttyd vim`, the web browser will show you a vim editor.
- Sharing single process with multiple clients: `ttyd tmux new -A -s ttyd vim`, run `tmux new -A -s ttyd` to connect to the tmux session from terminal.

# Client Options

- enable [ZMODEM](https://en.wikipedia.org/wiki/ZMODEM) / [lrzsz](https://ohse.de/uwe/software/lrzsz.html) file transfer support: `ttyd -t enableZmodem=true bash`
- enable [trzsz](https://trzsz.github.io/) file transfer support: `ttyd -t enableTrzsz=true bash`
- enable [Sixel](https://en.wikipedia.org/wiki/Sixel) image output support ([img2sixel](https://saitoha.github.io/libsixel) / [lsix](https://github.com/hackerb9/lsix)): `ttyd -t enableSixel=true bash`

[More](https://github.com/tsl0922/ttyd/wiki/Client-Options).

# Docker image

- Sharing single docker container with multiple clients: `docker run -it --rm -p 7681:7681 tsl0922/ttyd`.
- Creating new docker container for each client: `ttyd docker run -it --rm ubuntu`.

# Browser specifics

Chrome users might be interested in launching chrome as `chrome --app=https://www.example.com/ttyd`, as this allows Ctrl+n, Ctrl+w etc. to be passed to the terminal.