# Your first script

The best way to start a new script is to generate the basic one from a template. List all available templates:

```shell
$ scriptisto -g
Usage: -g <lang>. Available:
[
    "c",
    "chicken",
    "cpp",
    "crystal",
    ...
]
```

Then generate a new script. For example for Haskell:

```shell
$ scriptisto -g haskell | tee script.hs
#!/usr/bin/env scriptisto

-- scriptisto-begin
-- script_src: script.hs
-- build_cmd: ghc -O -o script script.hs && strip ./script
-- scriptisto-end

main = putStrLn "Hello, Haskell!"
```
Chmod and run it
```shell
$ chmod +x script.hs
$ ./script.hs
Hello, Haskell!
```
Try to run it second time - this time it will be very fast! `scriptisto` re-used the native optimized Haskell binary it built during the first run.

# Configuration in the comments

A little secret - `scriptisto` does not know it is a comment. It knows nothing about the language you use. Basically it looks for it's config in YAML format like this

```
...
...   scriptisto-begin
...   <--
...   <-- CONFIG HERE.
...   <-- 
...   scriptisto-end
...
```

Everything to the left of the `scriptisto-` indentation, or text higher or lower the `scriptisto-` block is ignored. Now you understand that for `scriptisto` the comment in C

```c
// scriptisto-begin
// script_src: main.c
// build_cmd: clang -O2 main.c -o ./script
// scriptisto-end
```

Turns to YAML config

```yaml
script_src: main.c
build_cmd: clang -O2 main.c -o ./script
```

You can freely put your config after your main code, this is a matter of style and preference.