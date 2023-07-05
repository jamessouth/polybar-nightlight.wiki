 <div>   <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/usage_dark.png">
        <img alt="usage" src="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/usage.png">
    </picture></div>
<!-- <a href="https://github.com/jamessouth/polybar-nightlight/wiki"> -->
<!-- </a> -->

After downloading the script, update the `displays` and `profiles` arrays as needed:
* to get your displays, run `xrandr --listmonitors | awk '{print $4}' ORS=' '`
* each [profile](https://askubuntu.com/questions/1003101/how-to-use-xrandr-gamma-for-gnome-night-light-like-usage) is a set of `red:green:blue` gamma output corrections

```bash
#!/usr/bin/env bash

displays=(eDP-1)
profiles=(
	1:1:1
	1:.97:.94
	1:.93:.88
	1:.90:.81
	1:.86:.73
	1:.82:.64
	1:.77:.54
	1:.71:.42
	1:.68:.35
	1:.64:.28
	1:.59:.18
	1:.54:.08
	1:.32:.03
	1:.18:.01
)

config="${XDG_DATA_HOME:-$HOME/.local/share}/$(basename "$0" .sh)"

source "$config"

len=${#profiles[@]}

case "$1" in
	"+" )    new_ind=$((ind+1 > len-1 ? len-1 : ind+1));;
	"-" )    new_ind=$((ind-1 < 0 ? 0 : ind-1));;
esac

new_prof="${profiles[$new_ind]}"

for display in "${displays[@]}"; do
	xrandr --output "$display" --gamma "${new_prof}"
done

echo "ind=${new_ind}" > "$config"
echo "${new_prof}"
```

### In your `bar`:
```ini
modules-left/center/right = ... nightlight ... 
enable-ipc = true
```

### In your `config`:
```ini
[module/nightlight]
include-file = ~/.config/polybar/nightlight
```

In your `nightlight` module file/section:
```ini
type = custom/ipc

#your formatting

initial = 1

hook-0 = bash ~/.config/polybar/nightlight.sh -
hook-1 = bash ~/.config/polybar/nightlight.sh +

scroll-up = "#nightlight.hook.0"
scroll-down = "#nightlight.hook.1"
#also available: click-left/middle/right, double-click-left/right
```
If you have set the `$XDG_DATA_HOME` environment variable, the script will maintain state there in a file called `nightlight`. If not, `~/.local/share/nightlight` is used as a fallback per the [XDG specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html). To initialize the state file simply restart your window manager or desktop environment to restart polybar. This will silently error the first time since the file is `source`d before it exists but after that `ind` will be available and it will be ok. Click or scroll to move among your various `r:g:b` profiles in `nightlight.sh`. To reset the index on startup put `echo "ind=0" > "${XDG_DATA_HOME:-$HOME/.local/share}/nightlight"` in your startup file prior to starting polybar.

