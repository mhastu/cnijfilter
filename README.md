# Canon IJ 3.40 — MG5100 series on modern Debian

This fork of [teast/cnijfilter](https://github.com/teast/cnijfilter) adapts Canon's legacy IJ Printer Driver 3.40 for the PIXMA MG5100 series to modern 64-bit Debian systems and improves interoperability with IPP clients.

> [!NOTE]
> This fork was developed with AI assistance (ChatGPT).
> This README is entirely AI-generated. Sorry for the slop, I just wanted all the work documented somewhere.
> Printing functionality has been tested on actual hardware.

The driver was tested with a Canon PIXMA MG5150 connected via USB to a Debian CUPS server, with printing from both Debian and Windows using the IPP printer interface. The original Canon rendering engine and proprietary model-specific libraries are retained; the build uses modern system libraries rather than installing obsolete PNG or TIFF packages.

## Features

- MG5100-specific build configuration (Canon model ID `373`).
- Socket address length fixes for modern GCC.
- Standard IPP-compatible glossy, semi-gloss and high-gloss photo paper choices.
- Configurable ink density and print quality through CUPS/PPD-aware clients.
- Automatic quality selection for ordinary media types.
- Lightweight paper preset using plain paper, quality `4` and density `-40`.
- Installation under `/opt/mg5100`, with a small number of system integration links.

## Requirements

- Debian on `amd64` (x86-64). The script uses Canon's `libs_bin64` proprietary binaries; ARM and other architectures are not supported by this procedure.
- CUPS and a USB-connected MG5100-series printer.
- Root privileges for system installation, but not for compilation.

The package list below is a consolidated starting point for the full build, including the graphical utilities compiled by the original script. Package names may vary with Debian releases.

```sh
sudo apt update
sudo apt install git build-essential autoconf automake libtool libtool-bin \
    pkg-config gettext autopoint intltool \
    libcups2-dev libcupsimage2-dev libxml2-dev libtiff-dev libpng-dev \
    libjpeg-dev libgtk2.0-dev libusb-dev libpopt-dev \
    cups cups-client cups-ipp-utils ghostscript
```

On Debian, `libtool-bin` supplies the `libtool` executable, whereas `libtool` supplies the Autotools integration. `libpopt-dev` supplies `popt.h`.

## Build and installation

### 1. Get the source

Clone this fork and check out the `mg5100-debian` branch (or the desired revision). Run the remaining build commands from the repository root.

```sh
# Substitute the URL of this fork.
git clone -b mg5100-debian <fork-url> cnijfilter
cd cnijfilter
```

Check the architecture:

```sh
dpkg --print-architecture
```

### 2. Prepare the installation prefix

For a **fresh installation**, create a temporary user-writable prefix. If `/opt/mg5100` already contains an installed driver, do not change its ownership while it is in use; back it up and plan the update separately.

```sh
sudo mkdir -p /opt/mg5100
sudo chown "$(id -u):$(id -g)" /opt/mg5100
```

### 3. Configure and compile

```sh
bash mg5100_build.sh configure
bash mg5100_build.sh build
```

Configuration and compilation logs are written to `logs/`. The legacy script does not check every `autogen.sh` exit status, so inspect the logs if configuration appears incomplete:

```sh
grep -inE 'error:|not found|undefined macro' logs/*.autogen.log
```

The script modifies the backend Makefile templates during configuration. Autotools may also update generated files and existing `COPYING` symlinks. These are local build side effects, not intended source changes.

### 4. Install the compiled components and modified PPD

```sh
bash mg5100_build.sh install
cupstestppd canonmg5100-ipp.ppd
install -m 644 canonmg5100-ipp.ppd /opt/mg5100/share/ppd/canonmg5100.ppd
```

`cupstestppd` may report warnings about legacy Canon paper-size names. A `PASS` result was obtained with these warnings present.

The current build script installs the original PPD, so the explicit replacement above is necessary.

### 5. Register the proprietary libraries

Create unversioned links using the actual installed filenames. The MG5100 uses `libcnbpo373.so.1.0.1`. The model-specific build script has been corrected to reference this version.

```sh
cd /opt/mg5100/lib
for lib in libcnbp*373.so.*; do
    [ -f "$lib" ] && [ ! -L "$lib" ] || continue
    link=${lib%%.so.*}.so
    if [ ! -e "$link" ] && [ ! -L "$link" ]; then
        ln -s "$lib" "$link"
    fi
done
cd -
```

Check the links before continuing. Then restore root ownership before registering anything system-wide:

```sh
sudo chown -R root:root /opt/mg5100
sudo chmod -R go-w /opt/mg5100
printf '%s\n' /opt/mg5100/lib | sudo tee /etc/ld.so.conf.d/canon-mg5100.conf
sudo /sbin/ldconfig
```

A warning that `libcnnet.so` is not a symbolic link can occur because Canon ships it as a regular file. It was not a blocker in the tested setup.

Verify the dependencies:

```sh
ldd /opt/mg5100/bin/cifmg5100
ldd /opt/mg5100/lib/cups/filter/pstocanonij
/sbin/ldconfig -p | grep -E 'libcnbp|libcnnet'
```

There should be no `not found` entries. Canon-specific libraries should resolve to `/opt/mg5100/lib`. The tested build uses `libtiff.so.6` and `libpng16.so.16`.

### 6. Integrate with CUPS

**Do not run `mg5100_build.sh symlink` as currently implemented.** Although the MG5100 library version has been corrected, the inherited routine still creates unnecessary global library links and does not safely handle existing files.

Check for a previous Canon installation first. Do not overwrite package-owned files or existing printer resources without inspecting them. The following commands are intended for a clean installation; `ln -sT` deliberately fails if a destination already exists instead of silently creating a nested link.

```sh
sudo mkdir -p /usr/share/cups/model
sudo ln -sT /opt/mg5100/lib/bjlib /usr/lib/bjlib
sudo ln -sT /opt/mg5100/bin/cngpij /usr/bin/cngpij
sudo ln -sT /opt/mg5100/lib/cups/filter/pstocanonij /usr/lib/cups/filter/pstocanonij
sudo ln -sT /opt/mg5100/share/ppd/canonmg5100.ppd /usr/share/cups/model/canonmg5100.ppd
```

The tested queue uses the standard CUPS USB backend. The Canon USB backend was also registered in the tested installation, but is not used by that queue. If needed, register it separately:

```sh
sudo ln -sT /opt/mg5100/lib/cups/backend/cnijusb /usr/lib/cups/backend/cnijusb
```

The network backend and graphical maintenance utilities are not required for the tested USB printing workflow.

```sh
sudo systemctl restart cups
sudo lpinfo -m | grep -i mg5100
sudo lpinfo -v
```

### 7. Create the printer queue

Use the USB device URI reported by `lpinfo -v`. Keep an existing Gutenprint queue until the new driver has been tested.

```sh
URI='usb://Canon/MG5100%20series?serial=YOUR_SERIAL&interface=1'
sudo lpadmin -p MG5150-CanonIJ -v "$URI" \
    -P /opt/mg5100/share/ppd/canonmg5100.ppd -E
sudo lpadmin -p MG5150-CanonIJ -o print-color-mode-default=color
```

Replace the example URI with the actual reported URI. Enable printer sharing if remote clients require it and your CUPS server is already configured for network access:

```sh
sudo lpadmin -p MG5150-CanonIJ -o printer-is-shared=true
```

A warning that PPD-based drivers are deprecated is expected on CUPS versions that still support them.

## Printing options

```sh
lpoptions -p MG5150-CanonIJ -l
```

The modified PPD exposes `CNDensity` and `CNQuality` to PPD-aware clients. Windows' Microsoft IPP Class Driver normally exposes standard IPP options rather than these proprietary controls.

| PPD media choice | Canon media argument | Behaviour |
| --- | --- | --- |
| `plain` | `plain` | Normal plain paper |
| `StationeryLightweight` | `plain` | Quality 4, density -40 |
| `PhotographicGlossy` | `glossypaper` | Glossy photo paper |
| `PhotographicSemiGloss` | `semigloss` | Semi-gloss photo paper |
| `PhotographicHighGloss` | `proplatinum` | High-gloss photo paper |
| `matte` | `matte` | Matte photo paper |
| `envelope` | `envelope` | Envelopes |

Other original Canon media choices remain available to PPD-aware clients. Not every proprietary identifier is recognised by Windows.

### Lightweight paper

The lightweight preset is intended for ordinary absorbent office paper (in the tested case, 80 g/m² paper) where the normal mode deposits too much ink. It uses Canon's plain paper mode, not a separate native Canon media mode.

Selecting `StationeryLightweight` **overrides** both manual density and quality selections, regardless of what the client displays. The preset was selected empirically for the tested printer, ink and paper; it is not a universal calibration.

### Manual adjustments

- `CNDensity`: -50 to +50, default `0`. These values are Canon adjustment units, not percentages of ink consumption.
- `CNQuality`: `Auto` or 1–4. `Auto` omits `--quality` so the rendering engine can select its own quality. Lower numerical values represent higher quality. Quality 5 was excluded after it failed to print in testing; other media/quality combinations have not been exhaustively tested.

Examples:

```sh
lp -d MG5150-CanonIJ /usr/share/cups/data/testprint
lp -d MG5150-CanonIJ -o MediaType=StationeryLightweight /usr/share/cups/data/testprint
lp -d MG5150-CanonIJ -o MediaType=plain -o CNDensity=-40 -o CNQuality=4 document.pdf
lp -d MG5150-CanonIJ -o MediaType=PhotographicGlossy -o InputSlot=asf photo.jpg
```

Load appropriate media and choose the matching paper size before printing photos. `asf` selects the rear tray.

## Windows / IPP clients

Inspect the media types advertised by CUPS:

```sh
ipptool -tv ipp://localhost/printers/MG5150-CanonIJ \
    /usr/share/cups/ipptool/get-printer-attributes.test | grep 'media-type-supported'
```

The modified PPD is intended to expose `photographic-glossy`, `photographic-semi-gloss`, `photographic-high-gloss` and `stationery-lightweight`. Check the actual advertised values on your CUPS version. Windows may cache printer capabilities; remove and re-add the printer if necessary.

Connect Windows to the shared CUPS queue using the server's IPP URL, for example `http://SERVER:631/printers/MG5150-CanonIJ`. The server must permit access from the client network. Select colour printing in Windows if it has retained a monochrome preference.

## Troubleshooting

Enable debug logging temporarily:

```sh
sudo cupsctl --debug-logging
lp -d MG5150-CanonIJ -o MediaType=StationeryLightweight /usr/share/cups/data/testprint
sudo grep 'Make cif options : choice=' /var/log/cups/error_log | tail -n 40
```

For the lightweight preset, look for `MediaType=plain`, `CNQuality=4` and `CNDensity=-40` in the filter's choice messages (the actual log format is `choice=VALUE(p_table->ppd_key=KEY)`). Inspect the whole job if needed. A successful `lp` submission alone does not establish that the job printed.

```sh
sudo cupsctl --no-debug-logging
```

If replacing an earlier Canon IJ installation, inspect package ownership with `dpkg -S` and queue drivers with:

```sh
sudo grep -E '^\*(NickName|ModelName|cupsFilter2?)' /etc/cups/ppd/*.ppd
lpstat -v
```

Back up `/etc/cups` and move conflicting **unowned** legacy files to a backup directory outside the CUPS and library search paths only after checking other queues and applications. In particular, check for duplicate Canon libraries, old filters, backends, PPDs and `/usr/lib/bjlib` resources. Do not remove package-owned files manually. Re-run `ldconfig` and test printing after cleanup. Scanner software using SANE is separate from this printing driver.

## Updating and rebuilding

After changing `pstocanonij/filter/pstocanonij.c`, the filter alone can be rebuilt with:

```sh
make -C pstocanonij
```

With printing idle, back up the installed filter and active PPD before replacing them:

```sh
sudo install -m 755 pstocanonij/filter/pstocanonij /opt/mg5100/lib/cups/filter/pstocanonij
sudo install -m 644 canonmg5100-ipp.ppd /opt/mg5100/share/ppd/canonmg5100.ppd
sudo lpadmin -p MG5150-CanonIJ -P /opt/mg5100/share/ppd/canonmg5100.ppd
```

Recheck queue defaults and IPP capabilities afterwards. Record the installed source revision with `git rev-parse HEAD` for reproducibility.

## Known limitations

- This is a community adaptation of a legacy driver, not an official Canon update.
- The current `mg5100_build.sh` is not a complete unattended installer. Its `symlink` action should be avoided; `all` only configures, builds and installs, despite the help text suggesting otherwise. Follow the manual integration steps above.
- The exact Debian release and all media combinations have not been documented or exhaustively tested. The dependency list reflects the installation process, not a verified clean-system CI build.
- The driver still relies on proprietary x86-64 Canon libraries and the legacy CUPS PPD/filter architecture.
- Network printing directly through Canon's proprietary backend and graphical maintenance tools have not been tested as part of this adaptation.

## Credits and licensing

Based on [teast/cnijfilter](https://github.com/teast/cnijfilter) and Canon's IJ Printer Driver 3.40 for Linux. Canon's original copyright notices and component-specific licence terms apply. The source and proprietary binaries may have different redistribution terms; consult the original licence documents before redistributing them. This project is not affiliated with Canon.
