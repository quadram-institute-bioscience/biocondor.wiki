# Retrieving raw data

Cache is built using multiple steps:
* Download the [BioConda JSON dataset](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/bioconda_cache/bioconda.json) using Conda REST APIs. This file contains 

```
[
    {
        "app_entry": {},
        "app_summary": {},
        "app_type": {},
        "builds": [
            "0"
        ],
        "conda_platforms": [
            "linux-64",
            "osx-64"
        ],
        "description": "None",
        "full_name": "bioconda/genblasta",
[...]        
        "html_url": "http://anaconda.org/bioconda/genblasta",
        "id": "5784b2b6fe3f5a5d67d618f2",
        "latest_version": "1.0.4",
        "license": "GNU",
        "name": "genblasta",
        "owner": "bioconda",
        "package_types": [
            "conda"
        ],
        "public": true,
        "revision": 1,
        "source_git_tag": {},
        "source_git_url": {},
        "summary": "genBlast is a program suite, consisting of two programs: genBlastA and genBlastG. genBlastA parses local alignments, or high-scoring segment pairs (HSPs) produced by local sequence alignment programs such as BLAST and WU-BLAST and identify groups of HSPs.",
        "url": "http://api.anaconda.org/packages/bioconda/genblasta",
        "versions": [
            "1.0.4"
        ]
    },
```
* 