# Power cut alerts on WhatsApp, from NUT

When the power goes at your office, `nut-whatsapp` tells you on WhatsApp, with the battery and the time that is left. When it is back, a second message says how long it was out. It is a `NOTIFYCMD` for [NUT, Network UPS Tools](https://networkupstools.org/). Messages leave from your own business number through [ArabyBot](https://arabybot.com/integrations/nut?lang=en) and Meta's official WhatsApp Business API, so there is no phone to keep connected.

- **One Python file** and nothing to install beside it. Python 3.6 or newer.
- **No message for a flicker.** It waits a minute, and says nothing when the power returns before that.
- **The internet may go too.** It keeps trying for about ten minutes. If the router was off all the time, the message about the return carries the whole cut.
- **It remembers over a shutdown.** When the battery ran empty and the server went down, the message about the return leaves after the server is up again.
- **Arabic, English and French**, and more than one phone.

What arrives:

> Server alert: Cairo office: power cut
> Details: Since 14:05. Battery 92%. Time left: 38 min.

> Server alert: Cairo office: the power is back
> Details: It was out from 14:05 to 15:17, 1 h 12 min. Battery 43%.

## Set it up

You need NUT with a UPS that `upsc` can read, on Linux.

**1. In ArabyBot.** Connect your WhatsApp number, then create a send key under *Developer tools*. It starts with `abk_`. ArabyBot is a paid service; Meta charges template messages by the recipient's country.

**2. The template.** WhatsApp delivers a business message at any hour only when it uses a template Meta approved. Create one named `server_alert` in the *utility* category, with two variables:

> Server alert: {{1}}
> Details: {{2}}
> Sent by your server.

It is the same template that our tools for Nagios, Checkmk and Zabbix use.

**3. The program.** As root:

```
install -m 755 nut-whatsapp /usr/local/bin/
install -m 640 -g nut /dev/null /etc/nut/whatsapp.conf
```

On Fedora, Rocky and AlmaLinux the folder is `/etc/ups`.

**4. Its settings**, in `/etc/nut/whatsapp.conf`:

```
key = abk_...
to = 201001234567, 966501234567
template = server_alert
language = en
name = Cairo office
wait = 60
```

**5. Try it:**

```
sudo -u nut nut-whatsapp test
```

**6. Tell upsmon.** In `/etc/nut/upsmon.conf`:

```
NOTIFYCMD /usr/local/bin/nut-whatsapp
NOTIFYFLAG ONLINE   SYSLOG+EXEC
NOTIFYFLAG ONBATT   SYSLOG+EXEC
NOTIFYFLAG LOWBATT  SYSLOG+EXEC
NOTIFYFLAG FSD      SYSLOG+EXEC
NOTIFYFLAG SHUTDOWN SYSLOG+EXEC
NOTIFYFLAG COMMOK   SYSLOG+EXEC
NOTIFYFLAG COMMBAD  SYSLOG+EXEC
NOTIFYFLAG NOCOMM   SYSLOG+EXEC
NOTIFYFLAG REPLBATT SYSLOG+EXEC
```

Leave out the lines of events you do not want to hear about. Then `systemctl restart nut-monitor`, and pull the plug of the UPS for a minute and a half.

**7. After a shutdown.** upsmon says nothing when it starts and the power is on. One line in `/etc/cron.d/nut-whatsapp` lets the message about the return leave then:

```
@reboot nut /usr/local/bin/nut-whatsapp boot
```

## Settings

| Setting | What it is |
|---|---|
| `key` | The send key from ArabyBot. |
| `to` | The phone with its country code, or several with commas between them. |
| `template`, `language` | The approved template and its language: `en`, `ar` or `fr`. The words the program adds exist in these three. Without a template a plain text goes out, which WhatsApp delivers only within 24 hours of that person's last message to your number. |
| `from` | The number to send from, when your account has more than one. |
| `name` | The place in the message. The server's host name by default. |
| `wait` | Seconds a cut must last before a message goes. 60 by default. |
| `state` | Where it remembers the cut. `/var/lib/nut/whatsapp.json` by default. |

## When a message does not arrive

Run step 5: the program says what went wrong. What happens when upsmon starts it is in the system's log: `journalctl -t nut-whatsapp`.

| What you see | What to do |
|---|---|
| Nothing at all in the log | upsmon did not start it. Look for `NOTIFYCMD` and `EXEC` in `upsmon.conf`, and restart `nut-monitor`. |
| `every user of this server can read …` | `chmod 640` on the settings file: it holds your send key. |
| `INVALID_KEY` | The key is wrong or was revoked. |
| `no answer from ArabyBot` | The server must be able to open `https://app.arabybot.com`. |
| Another code | It is described in the [send API guide](https://arabybot.com/guides/whatsapp-send-api-reference?lang=en). |

## Tests

`python3 tests/test_program.py` runs the program against a stand-in for the API. `tests/e2e.py` installs it beside a real NUT with the dummy UPS that comes with it, takes the power away for four seconds, then for longer, then until the battery is empty and upsmon shuts the server down, and reads what is sent each time. It was not tried with a UPS of metal and lead.

Also from ArabyBot: alerts on WhatsApp from [Nagios and Icinga](https://github.com/arabybot/nagios-whatsapp), [Checkmk](https://github.com/arabybot/checkmk-whatsapp), [Zabbix](https://github.com/arabybot/zabbix-whatsapp), and [Prometheus Alertmanager and Grafana](https://github.com/arabybot/arabybot-go#alerts-on-whatsapp).

<div dir="rtl">

## بالعربي

`nut-whatsapp` ملف واحد يرسل إلى واتساب حين تنقطع الكهرباء عن مكتبك أو سيرفرك، وفيه شحن البطارية والوقت المتبقي، ثم رسالة حين تعود بمدة الانقطاع. تخرج الرسالة من رقم شركتك عبر عربي بوت والواجهة الرسمية من ميتا. لا يرسل شيئًا لانقطاع أقل من دقيقة. [الشرح كامل بالعربية](https://arabybot.com/integrations/nut).

</div>

MIT licence. This project is not part of NUT and is not made by its team.
