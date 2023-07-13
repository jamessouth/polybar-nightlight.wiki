<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/letter_y_dark.png">
	<img align="left" alt="y" src="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/letter_y.png">
</picture>

ou can automate this module with [cron](https://wiki.archlinux.org/title/cron) to change the gamma output profile on a schedule. You [may also be able](https://bbs.archlinux.org/viewtopic.php?pid=2099329#p2099329) to incorporate automatic [backlight](https://wiki.archlinux.org/title/backlight) adjustments if you want to reduce brightness at the same time.

Check your `crontab` with `crontab -l`.

If it returns your existing `crontab`, run the following command to append to it; if it returns `no crontab for [your username]`, remove the first line. 
```bash
crontab -l > tempcron &&
echo "XDG_RUNTIME_DIR=/run/user/[your user ID]" >> tempcron && echo "*/30 21-23,0-3 * * * polybar-msg -p 999 action nightlight hook 1" >> tempcron && crontab tempcron && rm tempcron
```
This will:
* either copy your existing `crontab` to the `tempcron` file or create it anew.
* append the `XDG_RUNTIME_DIR` environment variable that polybar uses for inter-process messaging ([IPC](https://github.com/polybar/polybar/wiki/Module:-ipc)). You can get it with `echo $XDG_RUNTIME_DIR`. User IDs are as listed in the `/etc/passwd` file.
* append the cron job. You can use [crontab guru](https://crontab.guru/) to write a crontab schedule expression. This example runs every half hour from 9 pm to 3 am every day. It calls [polybar-msg](https://polybar.readthedocs.io/en/stable/user/ipc.html) with the `pid` of the bar containing the module. The number `999` in the example is arbitrary; we just need a number there so that the regex used to update the crontab will work. The cron job calls `hook 1` to increase the night shift effect but you can easily add another cron job to reverse the effect by calling `hook 2`. To test it out you can use `* * * * *` as the schedule expression, which will run every minute.
* update the `crontab` with the contents of `tempcron`.
* delete `tempcron`.

<p>&nbsp;</p>
<div align="center">
	<picture>
		<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/div_dark.png">
		<img alt="decorative divider" src="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/div.png">
	</picture>
</div>
<p>&nbsp;</p>

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/letter_y_dark.png">
	<img align="left" alt="y" src="https://raw.githubusercontent.com/jamessouth/polybar-nightlight/master/imgs/letter_y.png">
</picture>

ou can also edit your `crontab` with `crontab -e` to add these lines; you may have to set the `EDITOR` environment variable, e.g. with `export EDITOR="/usr/bin/vim"`. If you have any problems, you can see `cron`'s output with `journalctl -r` or `systemctl status [name of your cron service, e.g. cronie]` or set up email as described [here](https://wiki.archlinux.org/title/cron#Configuration). You can check your polybar PIDs by running `top`, then `shift-l` (L) and typing in 'polybar' then 'enter'. 

In your polybar launch script, replace the command you use to start your bar, which should be something like this:
```bash
polybar -q topbar &
```
with this:
```bash
crontab -l > cronhold; polybar -q topbar & jobs -p | xargs -I pid perl -pe "s/\d+(?= action nightlight)/pid/" cronhold | crontab; rm cronhold
```
and restart your window manager or desktop environment to restart polybar. This will:
* copy your existing `crontab` to the `cronhold` file
* start your bar and grab its `PID`
* pass the `PID` to `perl` as the `pid` variable, to replace the old `PID` in the `crontab`
* overwrite the `crontab` with the result
* delete `cronhold`

