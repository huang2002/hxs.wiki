# Usage

## Command Line Interface

*hxs* is provided as an [NPM](https://www.npmjs.com) package, so you can install it
via NPM and use it directly in your command line:

```bash
$ npm i -g hxs
...

$ hxs --help
A simple programming language written in JavaScript.

Usage:
  hxs <action> [options]

Actions:
  exec <files...>            Execute the given script file(s)
  repl                       Start REPL mode in command line

Options:
  --encoding, -e <value>     The encoding of input file (default: utf8)
  --module, -m               Enable module imports
  --help, -h                 Print help info

```

## Online REPL

An online REPL is available [here](https://hxs-repl.vercel.app).

## APIs

You can also use *hxs* as a lib in your own programs.
See [APIs](APIs) for more information.
