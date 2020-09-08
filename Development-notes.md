# Retrieving raw data

Cache is built using multiple steps:
* Download the [BioConda JSON dataset](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/bioconda_cache/bioconda.json) using Conda REST APIs. I contains the full list of packages as array, a single entry being [like this](Bioconda-entry).
By default the file is not retrieved if its age is less than 3 days.
This file contains already the most important informations related to all the BioConda packages, including the description that is not used for searches from the command line:

* Looping all packages, a package specific JSON is also retrieved. In this case this is skipped if the local version/build matches the one in the `bioconda.json`. An [example](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/bioconda_cache/n50.json) is provided.

* If the package has extra information associated, this can be fetched. In particular github.com and bioconductor.org are popular repositories that can be used to retrieve further text (documentation).
![Common repositories](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/docs/sources.png)



### Examples
Preview of `bioconda.json`: in total there are **7393** packages (10-01-2020):
![Distribution of package type](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/docs/bioconda-formats.png)

```
[
    {
        "conda_platforms": [
            "linux-64",
            "osx-64"
        ],
        "description": "None",
        "full_name": "bioconda/genblasta",
[...]        
        "html_url": "http://anaconda.org/bioconda/genblasta",
        "id": "5784b2b6fe3f5a5d67d618f2",
        "license": "GNU",
        "name": "genblasta",
        "package_types": [
            "conda"
        ],
        "public": true,
        "revision": 1,
        "summary": "genBlast is a program suite, consisting of two programs: genBlastA and genBlastG. genBlastA parses local alignments, or high-scoring segment pairs (HSPs) produced by local sequence alignment programs such as BLAST and WU-BLAST and identify groups of HSPs.",
        "url": "http://api.anaconda.org/packages/bioconda/genblasta",
        "versions": [
            "1.0.4"
        ]
    },
```