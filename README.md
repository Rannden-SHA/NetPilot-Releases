<div align="center">

# NetPilot

**Documentación, supervisión y gestión de la red de tu organización, en un solo sitio.**

Un producto de [NextCode Agency](https://nextcodeagency.com)

[![Versión estable](https://img.shields.io/github/v/release/Rannden-SHA/NetPilot-Releases?label=estable&color=2ea44f)](../../releases/latest)
[![Versión beta](https://img.shields.io/github/v/release/Rannden-SHA/NetPilot-Releases?include_prereleases&label=beta&color=f59e0b)](../../releases)
![Plataformas](https://img.shields.io/badge/plataformas-Windows%20%7C%20Linux%20%7C%20Docker-0a66c2)
![Actualizaciones firmadas](https://img.shields.io/badge/actualizaciones-firmadas%20Ed25519-6f42c1)

[Descargas](#descargas) · [Requisitos](#requisitos) · [Instalación](#instalación) · [Actualizar](#actualizar-y-canales) ·
[Verificar](#verificar-las-descargas) · [Licencia](#licencia) · [Soporte](#soporte) · [English](#english)

</div>

---

Este repositorio es el sitio oficial de descarga de NetPilot: aquí están los instaladores de cada versión, el manual
de usuario y los manifiestos firmados con los que cada instalación de NetPilot comprueba si hay una versión nueva.

**Qué es NetPilot.** NetPilot reúne en un solo sitio todo lo que hay en la red de una organización: sitios, racks,
dispositivos, equipos de usuario, cableado, direccionamiento IP, VLANs, redes WiFi y líneas de operador, con alzados
de racks, topología, mapa de sitios y planos. Encima de ese inventario añade, según los módulos que tengas,
descubrimiento y monitorización, copias de configuración, el agente RMM para equipos Windows y Linux, copias de
seguridad de equipos y de Microsoft 365, cumplimiento (ENS, NIS2, ISO 27001), informes de auditoría y multicliente
con tu marca.

## Descargas

Todas las versiones están en **[Releases](../../releases)**. La más reciente de cada canal aparece arriba.

| Para | Fichero | Qué es |
|---|---|---|
| **Windows** | `NetPilotSetup-<versión>.exe` | El instalador con asistente. Deja NetPilot como servicio de Windows |
| **Linux** (recomendado) | `netpilot-installer-<versión>.run` | Un solo fichero autoextraíble para cualquier distribución con systemd |
| **Debian y Ubuntu** | `netpilot_<versión>_all.deb` | El paquete para `apt` |
| **Linux, a mano** | `netpilot-<versión>.tar.gz` e `install.sh` | El programa comprimido y su guion de instalación |
| **Docker y Synology** | `netpilot-docker-<versión>.tar.gz` | La imagen ya construida, para `docker load` o Container Manager |
| **Manual de usuario** | `NetPilot-Manual-es.pdf` · `NetPilot-Manual-en.pdf` | El manual completo, en español y en inglés |
| **Medio de recuperación** | `netpilot-recovery-<versión>-amd64.iso` y su ficha `.json` firmada | El USB de arranque para restaurar un equipo entero desde sus copias de NetPilot |
| **Crear el USB en Windows** | `netpilot-usb-windows-amd64.exe` | El asistente que graba el medio de recuperación en un USB |
| **Huellas** | `SHA256SUMS.txt` | La suma SHA-256 de cada fichero de la versión |

Junto a cada versión se publican también el código fuente del software de terceros que lleva NetPilot
(`rustdesk-*-source.tar.gz`, `netpilot-recovery-<versión>-sources.tar`) y sus avisos (`THIRD-PARTY-recovery.txt`).

## Requisitos

| | Windows | Linux | Docker |
|---|---|---|---|
| **Sistema** | Windows 10 1607 o Windows Server 2016, de 64 bits (mejor Windows 11 o Windows Server 2019, 2022 o 2025) | 64 bits con systemd: Debian 11, Ubuntu 20.04, RHEL, Rocky o Alma 8, openSUSE, Arch… o posteriores | Cualquier servidor con Docker y Docker Compose, o un Synology con DSM 7.2 o posterior |
| **Antes de instalar** | Una cuenta de administrador local y Python 3.12 de 64 bits ([python.org](https://www.python.org/downloads/windows/)) | Acceso `root` o `sudo` | — |
| **Memoria** | 1 GB libre (NetPilot usa entre 150 y 400 MB) | 1 GB libre | 1 GB libre |
| **Disco** | 2 GB para el programa y 1 GB para los datos | 2 GB en `/opt` y 1 GB en `/var/lib` | — |
| **Red** | El puerto `8090` libre, u otro que elijas | El puerto `8090` libre, u otro que elijas | El puerto que publiques |

En ARM64, Linux también funciona, pero descarga sus dependencias de internet durante la instalación.

## Instalación

Instalar lleva entre 3 y 10 minutos. El asistente pregunta lo necesario: el puerto, la dirección de acceso, el HTTPS,
la base de datos y las copias de seguridad. Al terminar, NetPilot queda en marcha como servicio y se entra desde el
navegador, por ejemplo en `https://<servidor>:8090`.

**Windows.** Descarga `NetPilotSetup-<versión>.exe`, comprueba su huella y ábrelo como administrador. El asistente
crea el servicio, la regla del cortafuegos y la copia diaria.

**Linux, con el autoextraíble:**

```bash
chmod +x netpilot-installer-<versión>.run
sudo ./netpilot-installer-<versión>.run --lang es
```

`--sfx-check` lo comprueba sin instalar nada, y `--tui --dry-run` recorre el asistente entero sin cambiar nada.

**Debian y Ubuntu, con el paquete:**

```bash
sudo apt install ./netpilot_<versión>_all.deb
sudo netpilot-setup --lang es
```

**Docker:**

```bash
docker load -i netpilot-docker-<versión>.tar.gz
```

Después se arranca con Docker Compose o con `docker run`. El capítulo «Instalar en Linux o con Docker» del manual lo
explica paso a paso, también para un NAS Synology.

## Actualizar y canales

Cada instalación de NetPilot consulta el canal que tenga elegido y avisa cuando hay una versión nueva:

| Canal | Para quién | Manifiesto |
|---|---|---|
| **Estable** | Producción. Es el canal por defecto | [`channels/stable.json`](channels/stable.json) |
| **Beta** | Quien quiera probar antes lo que viene. Las versiones beta se marcan como *pre-release* | [`channels/beta.json`](channels/beta.json) |

El canal se cambia en `Administración › Sistema › Sistema y actualizaciones › Actualizaciones`.

**Antes de actualizar, haz una copia de seguridad y guárdala** (`Administración › Sistema › Sistema y actualizaciones ›
Copias de seguridad`). Cuando una versión cambia la base de datos, esa copia es la vuelta atrás segura. Las notas de
cada versión, en su página de [Releases](../../releases), dicen qué cambia y qué hay que tener en cuenta.

En Linux también se puede actualizar a mano con el instalador de la versión nueva:
`sudo ./netpilot-installer-<versión>.run --upgrade`.

## Verificar las descargas

Cada versión trae `SHA256SUMS.txt` con la huella de todos sus ficheros. Compárala antes de instalar.

**Windows (PowerShell):**

```powershell
Get-FileHash .\NetPilotSetup-<versión>.exe -Algorithm SHA256
```

**Linux:**

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Los manifiestos de los canales y la ficha del medio de recuperación van **firmados con Ed25519**. NetPilot no instala
ninguna actualización cuya firma o cuya huella no coincidan.

## Licencia

Sin licencia, NetPilot funciona gratis en **modo gratuito**: 1 sitio, 50 dispositivos (los equipos de usuario no
cuentan) y 2 usuarios. Incluye todo lo necesario para documentar una red: ubicaciones, racks, dispositivos, cables,
IPAM, topología, mapa, salud de la documentación, registro de cambios, importación y exportación.

El agente RMM y los módulos de pago necesitan una licencia firmada de NextCode Agency, ligada a tu servidor. Se activa
sin conexión a internet en `Administración › Licencia`.

NetPilot es software propietario de NextCode Agency. Este repositorio solo distribuye sus instaladores.

## Soporte

- **Manual:** `NetPilot-Manual-es.pdf`, en cada versión, y la ayuda dentro de la propia aplicación.
- **Contacto, presupuestos y licencias:** [nextcodeagency.com](https://nextcodeagency.com).
- **Problemas de seguridad:** escríbenos por la web antes de publicarlos, para poder arreglarlos primero.

---

<a id="english"></a>

<div align="center">

## English

</div>

This repository is the official download site for NetPilot: the installers of every version, the user manual and the
signed manifests every NetPilot installation uses to check for a new version.

**What NetPilot is.** NetPilot brings everything on an organization's network into one place: sites, racks, devices,
user endpoints, cabling, IP addressing, VLANs, WiFi networks and carrier lines, with rack elevations, topology, a site
map and floor plans. On top of that inventory, depending on your modules, it adds discovery and monitoring,
configuration backups, the RMM agent for Windows and Linux endpoints, endpoint and Microsoft 365 backups, compliance
(ENS, NIS2, ISO 27001), audit reports and multi-tenant with your own branding.

### Downloads

Every version is in **[Releases](../../releases)**; the latest one of each channel is at the top.

| For | File | What it is |
|---|---|---|
| **Windows** | `NetPilotSetup-<version>.exe` | The installer with its wizard; it sets NetPilot up as a Windows service |
| **Linux** (recommended) | `netpilot-installer-<version>.run` | One self-extracting file for any distribution with systemd |
| **Debian and Ubuntu** | `netpilot_<version>_all.deb` | The package for `apt` |
| **Linux, by hand** | `netpilot-<version>.tar.gz` and `install.sh` | The program archive and its install script |
| **Docker and Synology** | `netpilot-docker-<version>.tar.gz` | The ready-built image, for `docker load` or Container Manager |
| **User manual** | `NetPilot-Manual-en.pdf` · `NetPilot-Manual-es.pdf` | The full manual, in English and Spanish |
| **Recovery media** | `netpilot-recovery-<version>-amd64.iso` and its signed `.json` sheet | The boot USB to restore a whole endpoint from its NetPilot backups |
| **Make the USB on Windows** | `netpilot-usb-windows-amd64.exe` | The wizard that writes the recovery media to a USB drive |
| **Checksums** | `SHA256SUMS.txt` | The SHA-256 of every file in the version |

Each version also ships the source code of the third-party software NetPilot includes (`rustdesk-*-source.tar.gz`,
`netpilot-recovery-<version>-sources.tar`) and its notices (`THIRD-PARTY-recovery.txt`).

### Requirements

| | Windows | Linux | Docker |
|---|---|---|---|
| **System** | Windows 10 1607 or Windows Server 2016, 64-bit (better Windows 11 or Windows Server 2019, 2022 or 2025) | 64-bit with systemd: Debian 11, Ubuntu 20.04, RHEL, Rocky or Alma 8, openSUSE, Arch… or later | Any server with Docker and Docker Compose, or a Synology with DSM 7.2 or later |
| **Before installing** | A local administrator account and 64-bit Python 3.12 ([python.org](https://www.python.org/downloads/windows/)) | `root` or `sudo` access | — |
| **Memory** | 1 GB free (NetPilot uses 150 to 400 MB) | 1 GB free | 1 GB free |
| **Disk** | 2 GB for the program and 1 GB for data | 2 GB in `/opt` and 1 GB in `/var/lib` | — |
| **Network** | Port `8090` free, or another one you choose | Port `8090` free, or another one you choose | The port you publish |

On ARM64, Linux works too, but it downloads its dependencies from the internet while installing.

### Installing

Installing takes 3 to 10 minutes. The wizard asks what it needs: the port, the access address, HTTPS, the database and
backups. When it finishes, NetPilot runs as a service and you sign in from the browser, for example at
`https://<server>:8090`.

**Windows.** Download `NetPilotSetup-<version>.exe`, check its checksum and open it as administrator. The wizard
creates the service, the firewall rule and the daily backup.

**Linux, with the self-extracting installer:**

```bash
chmod +x netpilot-installer-<version>.run
sudo ./netpilot-installer-<version>.run --lang en
```

`--sfx-check` checks it without installing anything, and `--tui --dry-run` walks through the whole wizard without
changing anything.

**Debian and Ubuntu, with the package:**

```bash
sudo apt install ./netpilot_<version>_all.deb
sudo netpilot-setup --lang en
```

**Docker:**

```bash
docker load -i netpilot-docker-<version>.tar.gz
```

Then start it with Docker Compose or `docker run`. The manual's "Installing on Linux or with Docker" chapter explains
it step by step, also for a Synology NAS.

### Updates and channels

Every NetPilot installation checks the channel it is set to and tells you when there is a new version:

| Channel | For whom | Manifest |
|---|---|---|
| **Stable** | Production. It is the default channel | [`channels/stable.json`](channels/stable.json) |
| **Beta** | Anyone who wants to try what is coming first. Beta versions are marked as *pre-release* | [`channels/beta.json`](channels/beta.json) |

You change the channel in `Administration › System › System & updates › Updates`.

**Before updating, make a backup and keep it** (`Administration › System › System & updates › Backups`). When a
version changes the database, that backup is the safe way back. Each version's notes, on its
[Releases](../../releases) page, say what changes and what to keep in mind.

On Linux you can also update by hand with the new version's installer:
`sudo ./netpilot-installer-<version>.run --upgrade`.

### Verifying downloads

Each version comes with `SHA256SUMS.txt`, with the checksum of all its files. Compare it before installing.

**Windows (PowerShell):**

```powershell
Get-FileHash .\NetPilotSetup-<version>.exe -Algorithm SHA256
```

**Linux:**

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

The channel manifests and the recovery media sheet are **signed with Ed25519**. NetPilot never installs an update
whose signature or checksum do not match.

### License

Without a license, NetPilot runs for free in **free mode**: 1 site, 50 devices (user endpoints do not count) and 2
users. It includes everything you need to document a network: locations, racks, devices, cables, IPAM, topology, map,
documentation health, change log, import and export.

The RMM agent and the paid modules need a signed NextCode Agency license, bound to your server. You activate it
without an internet connection in `Administration › License`.

NetPilot is proprietary software by NextCode Agency. This repository only distributes its installers.

### Support

- **Manual:** `NetPilot-Manual-en.pdf`, in every version, and the help inside the application itself.
- **Contact, quotes and licenses:** [nextcodeagency.com](https://nextcodeagency.com).
- **Security issues:** write to us through the website before making them public, so we can fix them first.

---

<div align="center">

© NextCode Agency · NetPilot

</div>
