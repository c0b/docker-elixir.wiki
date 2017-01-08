## examples of using observer

since `erlang:19.2` images the tk libraries dependencies were added, hence running observer from the container is now possible; `elixir:1.4` is based on erlang19 images and released after `erlang:19.2`, so it has the same ability to run any erlang / elixir tk based apps, the most prominent one is the Erlang observer

while it depends which client X window is used, the actual way of how it works might be different:

### docker engine running on Linux local
mount bind the `~/.Xauthority`, like `docker run -it --rm -v ~/.Xauthority:/root/.Xauthority elixir`

### docker engine running on Linux remote, X over ssh
in many cases, if the localhost is not running Linux (like the Mac / Windows), the docker engine is running on remote Linux server (could be really remote, or in a virtual machine), need ssh with X forwarding, mount binding the `~/.Xauthority`, and set proper DISPLAY, and docker run with `--network=host`

```console
$ docker run -it --rm -v ~/.Xauthority:/root/.Xauthority -e DISPLAY=$DISPLAY --network host elixir
Erlang/OTP 19 [erts-8.2] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:10] [hipe] [kernel-poll:false]

Interactive Elixir (1.4.0) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> :observer.start
```

![observer with elixir:1.4](https://cloud.githubusercontent.com/assets/14798161/21749544/56e50f60-d555-11e6-80ed-0bb2f577d2c8.png)