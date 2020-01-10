Scans all packages for a regular expression in all fields.

## Usage
```
usage: grep_conda.py [-h] [-c CACHEDIR] -r REGEX [-k KEY] [-m MARGIN] [-v]

Generate BioCondor cache

optional arguments:
  -h, --help            show this help message and exit
  -c CACHEDIR, --cachedir CACHEDIR
                        Path to the cache directory[default: /Users/telatin/gi
                        t/hub/biocondor/scripts/../bioconda_cache]
  -r REGEX, --regex REGEX
                        Regular expression
  -k KEY, --key KEY     Properties to be scanned (default: all)
  -m MARGIN, --margin MARGIN
                        Extract MARGIN chars before and after the match
  -v, --verbose         Increase output verbosity
```

## Example
```
python3 scripts/grep_conda.py -r 'atac-seq'

[stream_atac] STREAM-Single-cell Trajectories Reconstruction, Exploration And Mapping of single-cell data. Preprocessing steps for single cell atac-seq data.
```