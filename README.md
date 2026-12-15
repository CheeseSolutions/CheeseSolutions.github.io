# cheesesolutions.github.io
The CheeseSolutions download site: **https://cheesesolutions.github.io/** (CheeseHub ADR 0022).

One generated page with every app's newest stable release and its install options, the visitor's platform first.
`.github/workflows/publish.yml` rebuilds it with `dotnet cheese site build` every 6 hours and on manual runs, from the
hub's `fleet.json`, each app's GitHub release and its `cheese.json`. Nothing here is edited by hand: change the
generator in [CheeseHub](https://github.com/CheeseSolutions/CheeseHub) (`src/CheeseSolutions.Build/Site`).

The Linux repositories live in their own repos and paths: [packages](https://github.com/CheeseSolutions/packages)
(`/packages/`) and [flatpak](https://github.com/CheeseSolutions/flatpak) (`/flatpak/`).

A publish run that fails is retried after 10 and 45 minutes. If it still fails, `publish-watch.yml` opens an issue here, and
the next successful run closes it (CheeseHub ADR 0028).
