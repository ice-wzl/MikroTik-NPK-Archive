# MikroTik-NPK-Archive
## ⚠️⚠️⚠️ The Firmware has moved ⚠️⚠️⚠️
- After adding in some new firmware this repo is simply growing too large. I have decided to stand up all the firmware on a web server: http://npk-archive.space
- Firmware is up to date as of 9/28/2026. With the move to a VPS, I have gained the ability to update the firmware more often as new MikroTik releases come out
- I am planning to write a very simple front end for this site in the future, for now you will have to endure with a simple nginx offering.
## Why this repo
- After the Margin Research findings were published about MikroTik routers, the company removed all download links to their older firmware. The only versions available for download are those that are not vulnerable to the Margin Research exploit. Historically, MikroTik has been very unfriendly to security researchers and jailbreaks of their routers. They go to great lengths to ensure little is known about how these devices actually function. Most of the public information regarding MikroTik internals come from security researches like Margin Research https://margin.re/pulling-mikrotik-into-the-limelight-2/, and Jacob Baines https://github.com/jacob-baines.

## Inspiration 
- As a researcher myself, I often want to download an older firmware image to flash onto a device, however finding older .npk files is increasingly difficult as the years progress. A Reddit user smileymattj realized that MikroTik didnt actually remove the old .npk files from their website, they simply removed the download link to them. Thus, if you were to take a download link to a new version and swap out the newer version with an older one you could download the older .npk https://www.reddit.com/r/mikrotik/comments/1dfvguh/archive_of_routeros_versions/
- MikroTik had a few variations in their URL scheme depending on what branch you were pulling from (stable, long-term, development, testing), however with a bit of massaging I was able to figure out their url schemes. They additionally used a slightly different url for their x86 .npk files.

## Are the backdoored?
- Short answer no. MikroTik makes it very difficult to backdoor their .npk files as Margin Research explains https://margin.re/pulling-mikrotik-into-the-limelight-2/.
- Additionally I am releasing the tool I used to pull their repo of .npk files. If you want to check if an .npk in this repo is backdoored simply use the tool to pull the identical version and compare SHA-256 hashes :)

## How do I use the download tool?

The downloader has two interactive modes: download one RouterOS package, or
download every available package from a selected release branch. It requires
Python 3 and the `requests` package:

````bash
python3 -m pip install requests
python3 npk_downloader.py --help
````

By default, version lists come from MikroTik's live historical changelog. If
that request fails, the downloader automatically falls back to the bundled
`changelog.txt` snapshot. You can explicitly select that offline source with:

- `--offline` to use `changelog.txt` (or the file supplied with `--changelog`)

The architecture menu includes ARM, ARM64, MIPS-BE, MIPS-LE, MMIPS, SMIPS,
TILE, PPC, and x86. The downloader handles MikroTik's different package naming
schemes automatically: RouterOS v6 and older use
`routeros-ARCH-VERSION.npk` (`powerpc` for PPC), while v7 normally uses
`routeros-VERSION-ARCH.npk` and omits the architecture from x86 filenames.

### Download one package

Run single-package mode and follow the prompts to choose an architecture,
release branch, and version:

````bash
python3 npk_downloader.py --single
````

Packages are written to `downloads/BRANCH/ARCH/` by default. To choose a
different archive root, use `--download-dir`:

````bash
python3 npk_downloader.py --single --download-dir /var/www/html/downloads
````

### Download a release branch

Run all-package mode and select a branch from the menu:

````bash
python3 npk_downloader.py --all
````

For a server archive, point both options at the existing download tree:

````bash
python3 npk_downloader.py --all \
  --existing-dir /var/www/html/downloads \
  --download-dir /var/www/html/downloads
````

Run this command once for each release branch you want to update. Selecting
`All historical releases` is also supported, but it stores the aggregate under
`downloads/all/`; select Long-term, Stable, Testing, and Development separately
when you want to preserve those branch directories.

`--existing-dir` recursively indexes packages that are already present and
skips duplicates by RouterOS version and architecture, even if an older v7 file
uses the reversed filename order. The option may be supplied more than once.
`--download-dir` controls where newly downloaded
`BRANCH/ARCH/FILENAME.npk` files are written. Downloads use a temporary `.part`
file and are moved into place only after the transfer completes.

The live and offline histories include RouterOS releases back to 3.30. The
downloader also includes 6.21 and 6.32, whose packages remain on MikroTik's
server even though they are omitted from the current historical changelog.
Older 2.x releases are not available through the same archive layout.

### Rebuild the web index

After downloading packages, run `build_index.py` against the same download
root. For a local checkout using the default `downloads/` directory:

````bash
python3 build_index.py
````

For the web server archive:

````bash
sudo python3 build_index.py \
  --downloads-dir /var/www/html/downloads \
  --output /var/www/html/firmware.json
````

The indexer scans `BRANCH/ARCH/*.npk`, generates the branch, architecture,
filename, and download URL consumed by `index.html`, and sorts the results. It
writes to a temporary file before atomically replacing `firmware.json`, so the
website never reads a partially generated index. Nginx does not need to be
reloaded after rebuilding this static JSON file.

### Typical server update workflow

1. Run `npk_downloader.py --all` for each branch you maintain, using the same
   `/var/www/html/downloads` path for `--existing-dir` and `--download-dir`.
2. Run `build_index.py` to regenerate `/var/www/html/firmware.json`.
3. Refresh the website and verify the new packages appear in the branch,
   architecture, and version filters.

## What do I do with an .npk file
- The easiest way to examine the firmware is to dump it with `binwalk`
- Simply run `binwalk -e routeros.npk`
- This command will extract the filesystem and you will have access to the MikroTik binaries for security research.

## If you find a version missing
- If you find a version missing, please let me know with the Pull Request, and I will do my best to find it for you!

