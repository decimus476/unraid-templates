# Unraid template for Emu Tracker web

The template for [Emu Tracker web](https://github.com/decimus476/emutracker-web) in Unraid's
**Community Applications** (the Apps tab): [`templates/emutracker-web.xml`](templates/emutracker-web.xml).

Emu Tracker downloads the newest releases of emulators, launchers and tools from their official
release pages and keeps an archive of the older ones. It collects the download files; it doesn't
install or update the programs themselves.

## Adding it by hand

Until it's in the Apps tab, add it in the Unraid terminal:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/emutracker-web.xml \
    https://raw.githubusercontent.com/decimus476/unraid-templates/main/templates/emutracker-web.xml
```

then **Docker > Add Container** and choose it under **Template**.

## For the maintainer

- One XML file per app in `templates/` (only emutracker-web for now; Emu Tracker's command-line
  template stays in its own repository, in `packaging/docker/unraid/`). `ca_profile.xml` stays at
  the top of the repository.
- Each template's `<TemplateURL>` is the raw GitHub address of that file, so installed copies
  pick up changes.
- Screenshots are in `screenshots/`, linked from the templates with `<Screenshot>`.
- Check changes with **Validate** and **Scan** in Community Applications' submit page.
