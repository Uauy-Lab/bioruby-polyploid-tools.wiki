
# Design amplicon primers

PolyMarker includes a tool to design genome-specific primers to amplify an arbitrary sequence. 

```
polymarker_capillary.rb --help
Usage: polymarker_deletions.rb [options]
    -r, --reference FILE             Fasta file with the assembly
    -m, --sequences FILE             Fasta file with the sequences to amplify. the format must be Chromosome:start-end. Chromosome
    should match the names to the entries in the fasta files as it is used as main target
    -o, --output_folder FOLDER       Path to a folder where the outputs are going to be stored
    -g, --genomes_count INT          Number of genomes (default 3, for hexaploid)
    -A, --allow_non_specific         If used, semi-specific and non-specific primers will be produced
    -d, --database PREFIX            Path to the blast database. Only used if the aligner is blast. The default is the name of the contigs file without extension.
    -a <sep>,<index>|nrgene|first_two|embl|morex|scaffold,
        --arm_selection              Function to decide the chromome arm
```


## Example

Reference genome ```7B_amplicon_test_reference.fa```:

```

```

Make the plast database:

```
makeblastdb -in 7B_amplicon_test_reference.fa -dbtype nucl
```


```
ruby polymarker_capillary.rb --reference 7B_amplicon_test_reference.fa --sequences 7B_amplicon_test.fa  --genomes_count 3  --output_folder 7B_amplicon_test_out --database 7B_amplicon_test_reference.fa
```


