# Unraid templates

Templates for Unraid's **Community Applications** (the Apps tab):

- [Emu Tracker web](https://github.com/decimus476/emutracker-web): [`templates/emutracker-web.xml`](templates/emutracker-web.xml)
- [OS Tracker web](https://github.com/decimus476/ostracker-web): [`templates/ostracker-web.xml`](templates/ostracker-web.xml)
- [OS Tracker](https://github.com/decimus476/ostracker) (command line, run on a schedule):
  [`templates/ostracker.xml`](templates/ostracker.xml). Setup: the project's
  [packaging/docker/README.md](https://github.com/decimus476/ostracker/blob/main/packaging/docker/README.md).

Emu Tracker downloads the newest releases of emulators, launchers and tools from their official
release pages and keeps an archive of the older ones. It collects the download files; it doesn't
install or update the programs themselves. OS Tracker does the same for operating system images
(Linux distributions, BSDs, rescue tools, appliances), checking each one's checksums and
signatures.

## Adding one by hand

Until it's in the Apps tab, add it in the Unraid terminal (`emutracker-web`, `ostracker-web` or
`ostracker`):

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/emutracker-web.xml \
    https://raw.githubusercontent.com/decimus476/unraid-templates/main/templates/emutracker-web.xml
wget -O /boot/config/plugins/dockerMan/templates-user/ostracker-web.xml \
    https://raw.githubusercontent.com/decimus476/unraid-templates/main/templates/ostracker-web.xml
wget -O /boot/config/plugins/dockerMan/templates-user/ostracker.xml \
    https://raw.githubusercontent.com/decimus476/unraid-templates/main/templates/ostracker.xml
```

then **Docker > Add Container** and choose it under **Template**.

## For the maintainer

- One XML file per app in `templates/` (emutracker-web, ostracker-web and ostracker; Emu Tracker's command-line
  template stays in its own repository, in `packaging/docker/unraid/`). `ca_profile.xml` stays at
  the top of the repository.
- Each template's `<TemplateURL>` is the raw GitHub address of that file, so installed copies
  pick up changes.
- OS Tracker's icons are linked from its own repositories (`assets/icon.png` in ostracker and
  ostracker-web); `icon.png` here is Emu Tracker's.
- Screenshots are in `screenshots/`, linked from the templates with `<Screenshot>`.
- Check changes with **Validate** and **Scan** in Community Applications' submit page.
