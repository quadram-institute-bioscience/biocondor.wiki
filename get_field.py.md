python3 scripts/get_field.py -k license | head
A tool to check the values of a specific attribute in BioConda packages (e.g. *licence*):

### Example command
```
python3 scripts/get_field.py -k license | head
```

Standard error:
```
Packages:      7393
 - With Key:   7393
  - Defined:   7313
   - String:   6773
    - Valid:   6773
```

Output:
```
#1	1246	Artistic-2.0
#2	567	MIT
#3	460	GPL-3
#4	407	GPL (>= 2)
#5	369	perl_5
#6	365	GPL-2
#7	318	LGPL
#8	265	varies; see http://genome.ucsc.edu/license
#9	178	GPLv3
#10	155	MIT + file LICENSE
#9	178	GPLv3
#10	155	MIT + file LICENSE
```

### Package name prefixes

Most packages are *bioconductor-*:

![Distribution of package type BioConductor](https://raw.githubusercontent.com/quadram-institute-bioscience/biocondor/master/docs/meta-chart.png)