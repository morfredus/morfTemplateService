# Journal des versions - morfTemplateService

Le format s'inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/)
et du [versionnage sémantique](https://semver.org/lang/fr/).

## [0.9.5] - 2026-12-25

### Fixed

- morfBeacon 0.9.1: a service moved to another port returns to its preferred port once it is free.

## [0.9.4] - 2026-12-24

### Changed

- **The HTTP port is now a preference.** When it is taken, the service listens on the first
  free port in 8788-9199 and announces it through morfBeacon instead of failing to start.
  morfBeacon vendored 0.9.0.

## [0.9.3] - 2026-12-01

### Changed

- Comments and documentation no longer name the former sandbox folder `01-Travail` (renamed in the workspace): the examples now say "the sandbox folder". No code change.

## [0.9.2] - 2026-11-17

### Changed

- Vendored morfDeploy resynchronised to 0.22.0: on Windows, the build libraries are recognised under MSYS2 (UCRT64) and verified with pacman instead of reported as "no package for this platform".

## [0.9.0] - 2026-11-07

### Changed

- `scripts/new-service.sh` and `.ps1` now generate a project with no trace of the template: the
  clone scripts, `ROADMAP.md`, `CONTRIBUTING.md` and the integration guide are removed; `README`,
  `README.fr`, `CHANGELOG` (0.1.0), `VERSION` (0.1.0) and the docs indexes are rebuilt from
  `scripts/skeleton/`; the `template` flag is dropped from `service.json` and `morfproject.json`
  gets `"type": "service"`.
- Both scripts end with a check that warns if `template` or `gabarit` is still found in the
  generated project (third_party and `.github` excluded).
- Comments, docs and config of the template itself no longer refer to being a template (the port
  8901 is described as provisional).
- `service.json` keeps the `template` flag in the template only, so `morf install` still skips it.

## [0.8.0] - 2026-11-07

### Security

- CSRF guard: a write (POST, PUT, PATCH, DELETE) whose `Origin` header names another host:port than
  `Host` is refused with `403 {"error":"cross_origin_forbidden"}`. Browserless clients (other
  services, curl) send no `Origin` and are unaffected. `Access-Control-Allow-Origin: *` is now sent
  on GET/HEAD only, never on writes. New `origin-check` ctest.

### Fixed

- SIGTERM and SIGINT now stop the event loop cleanly (Unix signal bridge), so `Service::stop()`
  runs on every systemd stop or update instead of the process dying without persisting its state.
- Everything written to stderr is flushed: warnings no longer stay buffered and absent from journald.
- The HTTP reply no longer blocks the main thread in `waitForBytesWritten`: the socket is closed
  asynchronously with a 10 s safety timer.

## [0.7.9] - 2026-10-15

### Changed

- Resync the vendored morfBeacon (0.8.0): `/status` can now carry the generic `activity/1`
  object (no behaviour change for this project).

## [0.7.8] - 2026-10-10

### Changed

- **Hardened systemd unit by default** (`ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`,
  `NoNewPrivileges`), as validated on morfNotify. A new service declares what it writes
  (`StateDirectory`, `LogsDirectory`, `CacheDirectory`, `ReadWritePaths`) or the write fails.

## [0.7.7] - 2026-10-10

### Changed

- Resync the vendored morfDeploy (0.21.2): `config push` skips identical files.

## [0.7.6] - 2026-10-10

### Changed

- Resync the vendored morfDeploy (0.21.1): `install`/`update` now copy `VERSION` next to the binary.

## [0.7.5] - 2026-09-29

### Changed

- **Vendored morfDeploy 0.21.0.** An update now brings the installed config fully up
  to the example: new keys also reach modules already present (matched by `id`),
  documentation comments follow the example, and keys a version declares in
  `removed_keys` (service.json) are deleted after a backup.

## [0.7.4] - 2026-09-27

### Changed

- Re-vendored morfBeacon to 0.7.2 (documentation-only release; `include/` and
  `src/` unchanged).

## [0.7.3] - 2026-09-27

### Changed

- Re-vendored morfDeploy to 0.20.7 (dead-code removal and punctuation only; no
  behaviour change).
- `ROADMAP.md`: dropped the `scripts/windows/update-service.ps1` idea; `service.py
  update` already covers Windows through morfDeploy's Windows backend.

## [0.7.2] - 2026-09-08

### Changed

- **Reference `service.json`: document `requires_shared_config` and stop suggesting a
  service deploys the shared parc file.** The `configs` comment no longer says an
  absolute destination "is how the shared parc configuration reaches /etc/morfsystem"
  (that pattern double-owned the file and broke a blank install of morfMonitor). It now
  states plainly: list only the service's own config; the shared
  `/etc/morfsystem/morfsystem.json` has a single owner (morfTools `config.py shared`)
  and is never deployed through a service. A new `_comment_requires_shared_config`
  documents the prerequisite flag for the rare service (e.g. morfMonitor) that needs the
  shared file present. Comment-only; no behaviour change for the template (never
  deployed).

## [0.7.1] - 2026-09-07

### Changed

- **Resync vendored morfBeacon to 0.7.1.** Picks up the async `/status` reply fix:
  the beacon status server no longer blocks the event loop draining a reply to a
  slow client, so the heartbeat can no longer be starved (which produced false
  "service down" alerts across the parc). No API change.

## [0.7.0] - 2026-09-06

### Added

- **The patron unit now declares `OnFailure=morf-alert@%n.service`**, so every service
  built from this template inherits the systemd -> morfNotify hard-failure alert (the
  `morf-alert@` bridge is provided and installed by morfNotify). With `Restart=always`,
  the alert fires only when systemd gives up after the start limit - a real failure, not
  a transient restart - so it is naturally not spammy. Remove the line for a service that
  should not alert.

## [0.6.0] - 2026-08-24

### Ajouté

- Support de référence du contrat générique **activité en cours** (`activity/1`,
  `morfSystem/docs/CONTRAT-ACTIVITE.md`). `IModule::activityJson()` (optionnel,
  vide par défaut) permet à un module de déclarer un travail long ; le registre
  l'agrège et `/status` l'expose sous `activity` quand un module travaille. Un
  nouveau service part ainsi avec le contrat déjà câblé, à remplir selon son
  métier (et à déclarer terminé à morfAnalytics, cf. le contrat §6).

## [0.5.2] - 2026-08-21

### Ajouté

- Enregistrement des compilations au niveau CMake (record_compile) : la durée de compile est signalée à morfAnalytics quel que soit le déclencheur (cmake --build direct, morf upgrade, déploiement morfDeploy).

## [0.5.1] - 2026-08-21

### Modifié

- Resynchroniser la copie vendorée de morfdeploy vers 0.17.3.

## [0.5.0] - 2026-08-20

### Ajouté

- Mise à jour de la copie vendorée de morfDeploy 0.14.0 pour le packaging avec
  provenance vérifiée.

## [0.4.3] - 2026-08-14

### Corrigé

- **Troncature des grandes réponses HTTP** dans `HttpServer::reply()`. La méthode
  écrivait la réponse puis appelait `disconnectFromHost()` sans drainer le tampon
  d'écriture : toute réponse dépassant la taille du tampon socket (~20 Ko constaté)
  arrivait coupée côté client. Le correctif attend maintenant que `bytesToWrite()`
  retombe à zéro (via `waitForBytesWritten`, avec délai de garde) avant de fermer.
  Bug découvert dans morfAnalytics (page `/photo` > 30 Ko coupée en plein `<script>`)
  et corrigé ici dans le patron, source de vérité du squelette repris par tout le parc.
- Resynchronisation de la copie vendorée de **morfBeacon** (`third_party/morf/beacon`)
  en 0.6.1 : même classe de bug corrigée dans son `StatusServer` (grande réponse
  `/status` coupée faute de drainage du tampon d'écriture).

## [0.4.2] - 2026-08-14

### Corrigé

- Suppression des tirets cadratins dans les fichiers du template (commentaires,
  docstrings, CMake, chaîne runtime, en-tête `LICENSE`, unité systemd), au profit
  du tiret simple imposé par la constitution. Le patron ne propage donc plus
  cette ponctuation interdite aux services clonés.

## [0.4.1] - 2026-08-14

### Modifié

- Resynchronisation de la copie vendorée de **morfBeacon**
  (`third_party/morf/beacon`) en 0.6.0, alignée sur le dépôt source
  (`IMetricsProvider.h`, `StatusServer.cpp`). Aucun changement de comportement.
- Ajout du marqueur de version manquant à la copie vendorée de **morfdeploy**
  (`third_party/morf/morfdeploy/VERSION` = 0.1.0) ; le code Python était déjà à
  jour. `morf doctor` de nouveau vert sur les copies vendorées.

## [0.4.0] - 2026-07-28

### Ajouté

- **Doctrine config / état / programme, posée comme référence du parc.** Nouveau
  document `docs/fr/FILESYSTEM.md` : le programme vit sous `/opt`, la config admin
  (lecture seule) sous `/etc/morfsystem/<service>`, et **l'état persistant généré
  par le service** (clés, coffres, curseurs, séquences de sync, index) sous
  `/var/lib/morfsystem/<service>`.
- **Composant `Paths`** (`include/morftemplate/Paths.h`, `src/Paths.cpp`) :
  résolution de la racine d'état via `$STATE_DIRECTORY` (posé par systemd), avec
  repli `/var/lib/morfsystem/<service>` (Linux) ou `%ProgramData%\morfsystem\<service>\state`
  (Windows).
- **Superposition de configuration** : la config admin de `/etc` (lecture seule)
  est fusionnée au chargement avec un fichier de surcharges éditables à
  l'exécution (`<service>.overrides.json`) rangé dans l'état. Le service n'écrit
  jamais dans `/etc`.

### Modifié

- **Unité systemd** : ajout de `StateDirectory=morfsystem/morftemplate` (systemd
  crée le dossier d'état possédé par l'utilisateur du service). Le manifeste
  `service.json` déclare un bloc `state_dir` par plateforme.

## [0.3.0] - 2026-07-28

### Modifié

- **Configuration regroupée sous `/etc/morfsystem/<service>`.** Tout le parc
  partage désormais un point d'entrée UNIQUE dans `/etc` (`/etc/morfsystem/`),
  qui contient le fichier partagé `morfsystem.json` et un sous-dossier par
  service, au lieu d'un `/etc/<service>` par service à la racine de `/etc`. Sous
  Windows : `%ProgramData%\morfsystem\<service>`. Les données restent sous
  `/opt/<service>`. L'ancien `/etc/<service>` est adopté à l'installation
  (`migrate_from`).


## [0.2.2] - 2026-07-26
### Ajouté

- **Déclaration de l'API dans `/status`, comme modèle.** Le squelette montre
  désormais comment un service se rend « bavard » pour le parc : lister son API
  dans `fillAnnouncedDetail` (`include/morftemplate/SelfDescription.h`), puis la
  laisser sérialiser par `morfbeacon::describeService` dans `/status`. Sans
  interface web, seul le bloc `api` est émis ; le commentaire explique comment
  déclarer une `web_ui` le cas échéant. Tout nouveau service copie ce patron.

### Modifié

- **`new-service.sh` suggère un port concret.** Le script exécute
  `ecosystem-check.py … next-port` de morfTools et affiche le plus petit port
  libre du bloc service à réserver, au lieu de « choisir un port libre ». Lire le
  registre à l'œil pour trouver un trou est précisément ce qui met deux projets
  sur le même numéro. Le rappel mentionne aussi que `morf doctor` refuse tout
  port de la plage template en production.


## [0.2.1] - 2026-07-22
### Modifié

- **Installation, mise à jour et désinstallation par `./service.py`** - point
  d'entrée unique multiplateforme (morfdeploy), en remplacement des scripts
  `install-service.sh`/`.ps1`. Le binaire de ce service est inchangé ; seul son
  mode de déploiement évolue.
- **La configuration vit désormais dans `/etc/morftemplate`** (convention Linux),
  séparée du binaire dans `/opt/morftemplate`. Le déplacement est déclaré : la config
  existante est adoptée, jamais écrasée.
- **Enrichissement à la mise à jour** : une clé introduite par une nouvelle
  version est ajoutée avec sa valeur par défaut, sans jamais toucher vos réglages.

## [0.2.0] - 2026-07-21

### Corrigé

- **Le gabarit livrait le port 8799, déjà attribué à morfAnalytics.** Tout
  service créé par la procédure recommandée démarrait donc sur un port occupé -
  échec de *bind*, ou pire, réponses provenant du mauvais service. Le défaut
  était situé sur le chemin nominal : il ne frappait pas un usage marginal, mais
  la voie officielle d'extension de l'écosystème.

  Le port passe à **8901**, dans le bloc 8900-8999 réservé aux gabarits et aux
  exemples. Un port de cette plage ne peut pas être confondu avec une
  attribution du parc : un projet cloné qui n'a pas encore réservé le sien est
  visiblement inachevé, au lieu d'entrer silencieusement en conflit.

- **La correction porte sur toute la chaîne, pas seulement sur la
  configuration.** `ServiceConfig::httpPort` valait aussi 8799 : ce défaut
  *compilé* s'applique quand aucun fichier de configuration n'est trouvé, si
  bien qu'un service correctement configuré pouvait malgré tout retomber sur le
  port de morfAnalytics. Sont alignés : `config/morftemplate.example.json`,
  `include/morftemplate/ServiceConfig.h`, `examples/minimal/main.cpp`, les deux
  README et les deux scripts d'installation de service.

### Ajouté

- `scripts/new-service.(sh|ps1)` rappelle désormais, en fin d'exécution, que le
  projet généré hérite d'un port de gabarit et indique la marche à suivre :
  réserver un port dans `ports.allocations` de `morfTools/ecosystem.json`, le
  reporter aux **deux** emplacements, puis vérifier avec `morf doctor`. Le
  script renommait les fichiers sans jamais mentionner le port, ce qui laissait
  l'étape entièrement à la mémoire de l'utilisateur.

### Modifié

- Documentation d'amorçage mise à jour avec les noms canoniques des projets.

## [0.1.1] - 2026-07-19

### Modifié

- **Copie vendorée de morfBeacon resynchronisée en 0.2.0** (champ `capabilities`
  du heartbeat). Ajout purement additif et facultatif ; ce projet n'annonce
  aucune capacité et son comportement est strictement inchangé. La
  resynchronisation évite que la copie embarquée ne dérive de l'amont.


### Corrigé

- **La mise à jour ne livrait jamais les nouveaux paramètres de configuration.**
  `update-service.sh` ne recopiait que le binaire et laissait `morftemplate.json`
  intact, par souci de préserver les réglages locaux. Conséquence : un paramètre
  introduit après l'installation restait absent indéfiniment, et la fonction
  correspondante ne s'activait jamais **sans que rien ne le signale**. La mise à
  jour **complète** désormais la configuration (`scripts/linux/merge-config.py`) :
  les valeurs déjà en place ne sont jamais modifiées, les clés manquantes sont
  ajoutées puis listées, et une sauvegarde précède toute écriture. Option
  `--no-config` pour laisser la configuration strictement intacte.
- **La configuration absente n'était pas recréée.** Après une installation
  partielle ou une suppression du dossier, la mise à jour laissait le service
  démarrer sans configuration. Elle est désormais recopiée depuis l'exemple.
- **L'unité systemd n'était pas rafraîchie.** Une modification du fichier
  `.service` dans le dépôt ne parvenait jamais à `/etc/systemd/system` : le
  service continuait de tourner avec l'ancienne définition.

## [0.1.0] - 2026-07-16

### Ajouté

- **Squelette réutilisable de service morfSystem**, distillé de morfSensor et
  morfNotify : architecture identique, sans code métier.
- **Point d'extension `IModule`** + `ModuleFactory` + `ModuleRegistry` ; module
  de démonstration `ExampleModule` fonctionnel.
- **Serveur HTTP générique** (GET + POST avec corps) : `/status` (compatible
  morfBeacon), `/healthz`, `/modules`, `/modules/{id}`, `POST /example`.
- **Chargeur de configuration JSON** (`ServiceConfig`, liste `modules`).
- **Annonce LAN via morfBeacon** embarqué (vendoré dans `third_party/morf/beacon`).
- **Installation en service** : `scripts/linux/` (systemd) **et**
  `scripts/windows/install-service.ps1` (Planificateur de tâches, sans dépendance).
- **Scripts de clonage** `scripts/new-service.(sh|ps1)` : amorcent un nouveau
  projet en remplaçant tous les noms ; le résultat compile tel quel.
- Documentation FR (architecture, guide de création d'un service).
