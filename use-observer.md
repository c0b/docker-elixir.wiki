## examples of using observer

since `erlang:19.2` images the tk libraries dependencies were added, hence running observer from the container is now possible; `elixir:1.4` is based on erlang19 images and released after `erlang:19.2`, so it has the same ability to run any erlang / elixir tk based apps, the most prominent one is the Erlang observer

while it depends which client X window is used, the actual way of how it works might be different:

### docker engine running on Linux local
mount bind the `~/.Xauthority`

### docker engine running on Linux remote

