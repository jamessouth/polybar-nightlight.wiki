### Usage

Click/scroll to move among your various `r:g:b` profiles in `nightlight.sh`:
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

### In your `config`:
```ini
[module/nightlight]
include-file = /home/username/.config/polybar/nightlight
```

### In your `bar`:
```ini
modules-left/center/right = ... nightlight ... 
enable-ipc = true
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
#also click-left/middle/right, double-click-left/right
```

### Data Persistence with `nightline.sh`:
On the initial run, hook-0 is called (with no arg). If available, the script will use the value in `$XDG_DATA_HOME/nightlight`. Otherwise, it will use the last element of the `profiles` array and write the previously mentioned state file.