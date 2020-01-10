## Description
Tool to download JSON files from **BioConda**: the global list (`bioconda.json`) and the JSON metadata for each package. If the bioconda.json is recent, it won't be downloaded. If the package version is equal to the version in bioconda.json, it won't be downloaded.

## Usage
```
usage: saveBiocondaCache.py [-h] -o OUTDIR [-d DBDAYS] [-v]

Generate BioCondor cache

optional arguments:
  -h, --help            show this help message and exit
  -o OUTDIR, --outdir OUTDIR
                        Path to the output directory
  -d DBDAYS, --dbdays DBDAYS
                        Re-download bioconda.json if older than DAYS days
  -v, --verbose         Increase output verbosity
```