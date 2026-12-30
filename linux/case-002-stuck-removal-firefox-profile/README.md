# Case 002: Removing Snap on Ubuntu 24.04: A Stuck Removal and a Firefox Profile That Did Not Move

**Investigation date:** 16–18.05.2026
**Status:** Partially resolved
**Environment:** Acer Aspire E1-531 (Pentium B960, 7.6 GiB RAM, WDC WD3200BPVT 320 GB HDD); Ubuntu 24.04.2 LTS (kernel 6.8), GNOME on Wayland

## Summary

Tuning an old laptop began with removing Snap and moving Firefox out of it. The removal hung until snapd was disabled and purged. The old Firefox profile did not come across, and a 12.9 GB profile folder, probably the old one, was later deleted. A typing lag proved to be limited to one chat input box, and the HDD showed 1.68 million head load cycles against a rating of 600,000.

## Hypotheses and verdicts

| Hypothesis | Origin | Test by the investigator | Verdict | Evidence |
|---|---|---|---|---|
| `snap abort` or a snapd restart frees the stuck removal | AI | Both were run | Refuted: the change stayed in progress and the restart job was canceled | Steps 2, 3 |
| `q3f4xvux.default` is an old or spare profile that can go | AI | Folder deleted | Likely wrong (analysis): it predates the migration and the old data had not come back | Step 6 |
| The copied folders are in order, so Firefox will see the old data | AI | Firefox started | Refuted: the previous profile could not be restored (reported) | Steps 5, 6 |
| The session is X11, so Xorg tuning applies | Pasted AI summary, then AI | Xorg file edited | Refuted premise: the session ran on Wayland | Steps 4, 10 |
| Typing lag comes from system-wide load (HDD, IBus, picom) | AI | Typed in other places | Contradicted: the lag was only in the chat input box | Step 10 |
| The HDD is far beyond its head load rating | AI | `smartctl -a` | Confirmed: 1,683,508 cycles against 600,000 | Step 11 |
| Head parking is what causes the lag | AI | None | Unverified; it does not explain a lag in one input box | Steps 10, 11 |
| The weekly cron entry will run the cleanup | AI | Script run by hand, `crontab -l` | Unverified: no scheduled run is recorded, and `sudo` in a user cron job cannot prompt for a password | Step 9 |
| The Bluetooth adapter is missing at hardware level | AI | `rfkill`, `lsusb` | Partly confirmed: no Bluetooth device was enumerated; removed or disabled is not determined | Step 9 |
| Removing Snap will lower the CPU load | AI | Snap removed | Unverified: no before/after measurement | Steps 1–4 |

## Chronology

Evidence tags: `log` text pasted into the chat, `screenshot` screenshot or photo, `reported` the investigator's statement only. `AI` marks a statement by the assistant and `analysis` an inference made while writing this case. Steps follow the order of the conversation.

The session opened with an AI-written summary of earlier tuning, pasted by the investigator: swappiness 10, zram, animations off, Tracker masked, session "X11".

**1. Profile copy and Snap removal.** `screenshot` `cp -r ~/snap/firefox/common/.mozilla ~/.mozilla` was started and then suspended with Ctrl+Z (`[1]+ Stopped`). `sudo snap remove firefox` followed and sat at `Save data of snap "firefox" in automatic snapshot set #3`. It was suspended the same way.

![Terminal showing the profile copy stopped as job 1 and snap remove saving an automatic snapshot](evidence/snap_firefox_error.jpg)

![Terminal showing snap remove stopped as job 2 and the purge attempt refused with a change in progress](evidence/sudo_snap_remove_purge_firefox.jpg)

**2. A change that would not end.** `screenshot` `snap remove --purge` answered `error: snap "firefox" has "remove-snap" change in progress`. `snap changes` showed change 428 as `Doing`. After `sudo snap abort 428` it showed `Abort`, and the error stayed. `AI` The assistant read `Abort` as the way being clear.

![Snap change 428 shown as Doing, then as Abort after snap abort, with the purge still refused](evidence/snap_errors.jpg)

**3. Restart refused.** `screenshot` `sudo systemctl restart snapd` returned `Job for snapd.service canceled.`

![Terminal showing systemctl restart snapd ending with Job for snapd.service canceled](evidence/sudo_systemctl_restart.jpg)

**4. Disabling snapd.** `screenshot` A later `--purge` still failed. `systemctl disable --now snapd.service snapd.socket` removed both units from startup and warned that `snapd.socket` was still active.

![Terminal showing snapd service and socket disabled with a warning that the socket is still active](evidence/snapd_service_disabling.jpg)

The dock then filled with mounted volumes. After the suggested cleanup (unmount, `apt purge snapd`, removal of the Snap directories) the panel was reported clear.

![Ubuntu dock with a row of volume icons, one labelled 636 MB Volume](evidence/side_bar_many_trash.jpg)

`log` A GNOME Shell restart with Alt+F2, `r` answered `restart is not available on Wayland`. `AI` The assistant agreed that Ubuntu 24.04 runs Wayland by default.

**5. Firefox outside Snap.** `AI` The assistant gave Mozilla PPA commands for a `.deb`; the package source is not recorded. `screenshot` Afterwards `~/.mozilla` held `firefox`, `extensions` (dated 25.02.2024) and a second `.mozilla` dated 16.05.2026:

![The .mozilla folder containing extensions, firefox and a nested .mozilla folder](evidence/mozilla_directory.jpg)

`log` The nested folder held `Crash Reports`, `Pending Pings` and `q3f4xvux.default`, with no `profiles.ini`. `analysis` A second `.mozilla` is what `cp -r` creates when the target folder already exists. Whether the suspended copy was resumed is not recorded. `AI` The suggested fix moved files inside `~/.mozilla/firefox`, but the nested folder sat one level higher.

![The firefox folder with a default-release profile changed that day and q3f4xvux.default dated 29 April](evidence/mozilla_firefox_directory.jpg)

`screenshot` `6odyydtm.default-release` (49 items) was in use that day. `q3f4xvux.default` (73 items) had last changed on 29.04.2026, before the migration.

**6. The old profile.** `reported` The previous profile could not be restored. The `firefox` folder was about 13 GB, `q3f4xvux.default` alone 12.9 GB, and the investigator deleted it. `AI` The assistant had called it an old or spare profile and then called the deletion a win. `analysis` Its date predates the migration, its name matches the folder in the copy, and the active profile was a different, new one, so it was probably the profile with the old bookmarks and passwords.

**7. Browser tuning.** `reported` The disk cache was turned off, and uBlock Origin and h264ify (60 fps blocked) were set up. No measurement of their effect is recorded.

**8. Services and a backup attempt.** `log` CUPS and Avahi were disabled; CUPS socket and path units stayed active. `screenshot` Copying the profile to a network share failed on the `lock` file with `Symlinks not supported by backend`. `AI` An archive was proposed; whether one was made is not recorded.

![File manager error copying the lock file to an SMB share, symlinks not supported by backend, address and share name redacted](evidence/error_while_copying_lock.jpg)

**9. Cleanup script, Bluetooth, autostart.** `log` `~/clean_system.sh` (Firefox cache removal, `sudo apt autoremove`, `sudo journalctl --vacuum-time=7d`) ran by hand and freed 0 B of journals, after `chmod` had first failed with `Operation not permitted`. A crontab line starts it on Mondays at 12:00. `rfkill list` showed only wireless LAN entries and `lsusb` no Bluetooth device. `screenshot` `picom` and Blueman were still in the autostart list; `picom` also ran in the LXQt session of [Lubuntu Case 001](../../lubuntu/case-001-legacy-IDE-drive-USB-adapter-Lubuntu-installer/).

![Startup Applications list with Blueman Applet, picom and SSH Key Agent enabled](evidence/additonal_startup_programs.jpg)

**10. Typing lag.** `reported` Letters appeared late while typing. `screenshot` System Monitor listed `gdm-wayland-session`:

![System Monitor process list including gdm-wayland-session, user column redacted](evidence/system_monitor_enter_freezes.jpg)

`AI` Stating that the investigator was on X11, the assistant had `/etc/X11/xorg.conf.d/20-intel.conf` created. `log` The file collected three `Device` sections; a Wayland session does not read it. `reported` The deciding observation: the lag occurred only when typing directly into the chat input box, and nowhere else. Workaround: write the query in a text file and paste it.

**11. Disk health.** `log` On 18.05 the HDD passed SMART with no reallocated or pending sectors and no logged errors. It showed 1,683,508 load cycles in 20,232 power-on hours, about 83 per hour. Western Digital rates the Scorpio Blue for 600,000 load/unload cycles. `AI` The assistant blamed the lag on head parking and saw an SSD as the only further speed-up. The swap is [Case 003](../case-003-ssd-swap-installer-boot-data-restore/).

## Key outputs

```text
error: snap "firefox" has "remove-snap" change in progress
ID   Status  Spawn            Ready  Summary
428  Abort   today at 22:18   -      Remove "firefox" snap
Job for snapd.service canceled.
```

`sudo smartctl -a /dev/sda`, 18.05.2026 (excerpt):

```text
Device Model: WDC WD3200BPVT-22JJ5T0
SMART overall-health self-assessment test result: PASSED
  4 Start_Stop_Count 0x0032 067 067 000 Old_age Always - 33871
  5 Reallocated_Sector_Ct 0x0033 200 200 140 Pre-fail Always - 0
  9 Power_On_Hours 0x0032 073 073 000 Old_age Always - 20232
191 G-Sense_Error_Rate 0x0032 001 001 000 Old_age Always - 1590
193 Load_Cycle_Count 0x0032 001 001 000 Old_age Always - 1683508
197 Current_Pending_Sector 0x0032 200 200 000 Old_age Always - 0
199 UDMA_CRC_Error_Count 0x0032 200 200 000 Old_age Always - 0
No Errors Logged
```

## Open questions

- Was `~/.mozilla/.mozilla`, which also held a `q3f4xvux.default`, deleted as the assistant suggested? If not, it may still hold part of the old profile.
- Did the CPU load drop after Snap was removed? It was not measured.
- What makes the one chat page slow to type in?

## Sources

- Western Digital, WD Scorpio Blue specification sheet, load/unload cycle rating ([archived copy](https://archive.org/download/manualsonline-id-2685502a-437a-44ca-a250-6686d4d887f1/2685502a-437a-44ca-a250-6686d4d887f1.pdf)).
