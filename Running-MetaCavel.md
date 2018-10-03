Once you have prepared the input data, you can run MetaCarvel. These are the options to run MetaCarvel:

```
ython run.py -h
usage: run.py [-h] -a ASSEMBLY -m MAPPING -d DIR [-f FORCE] [-r REPEATS]
              [-k KEEP] [-l LENGTH] [-b BSIZE] [-v VISUALIZATION]

MetaCarvel: A scaffolding tool for metagenomic assemblies

optional arguments:
  -h, --help            show this help message and exit
  -a ASSEMBLY, --assembly ASSEMBLY
                        assembled contigs
  -m MAPPING, --mapping MAPPING
                        mapping of read to contigs in bam format
  -d DIR, --dir DIR     output directory for results
  -f FORCE, --force FORCE
                        force re-run of pipeline, will remove any existing
                        output
  -r REPEATS, --repeats REPEATS
                        To turn repeat detection on
  -k KEEP, --keep KEEP  Set this to keep temporary files in output directory
  -l LENGTH, --length LENGTH
                        Minimum length of contigs to consider for scaffolding
  -b BSIZE, --bsize BSIZE
                        Minimum mate pair support between contigs to consider
                        for scaffolding
  -v VISUALIZATION, --visualization VISUALIZATION
                        To generate .db file for AsmViz visualization program
```

You can tune multiple options to run MetaCarvel. In the most simple mode, you can run MetaCarvel as:

```
python run.py -a contigs.fasta -m alignment.bam -d output 
```

There are multiple options you can tune for your data. Suppose you want MetaCarvel to find repeats while scaffolding, you can run MetaCarvel as follows:

```
python run.py -a contigs.fasta -m alignment.bam -d output
```