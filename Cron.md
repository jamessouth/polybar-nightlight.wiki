### Automate with cron
You can automate this module with [cron](https://wiki.archlinux.org/title/cron) to modify the night shift effect on a schedule. If you already have some cron jobs you can run
```bash
crontab -l > tempcron && \
echo "XDG_RUNTIME_DIR=/run/user/1000" >> tempcron && \
echo "*/30 21-23,0-3 * * * polybar-msg -p 1 action nightlight hook 1" >> tempcron && \
crontab tempcron
```
to:
* copy your existing `crontab` to the `tempcron` file
* append the `XDG_RUNTIME_DIR` environment variable that polybar uses for inter-process messaging (IPC). You can get it with `echo $XDG_RUNTIME_DIR`.
* append the cron job. You can use [crontab guru](https://crontab.guru/) to write a crontab schedule expression. This example runs every half hour from 9 pm to 3 am every day. It calls [polybar-msg](https://polybar.readthedocs.io/en/stable/user/ipc.html) with the `pid` of the bar containing the module. The number `1` in the example is arbitrary; we just need a number there so the regex we use later to update the crontab will pick up the correct job. Here we're calling `hook 1` to increase the night shift effect but you can easily add another cron to reverse the effect by calling `hook 2`.
* todo


or use `crontab -e` to add the 