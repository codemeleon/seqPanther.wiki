# SeqPanther

Before you start, please [README](https://github.com/codemeleon/seqPanther).

## Data you have

### BAM file(s)

Short reads mapped to a reference genome.

### FASTA file

Must contain the reference sequence a user wants to analyze.

### GFF files

Must contain the reference sequence a user wants to analyze and have coding regions annotated.

## Checking reference sequence id

### In a bam file

`samtools view -H bam_file.bam | grep ^@SQ | grep 'seq_id'`

### In a fasta file

`grep ">seq_id" fasta_file.fasta`

### In a gff file

`grep "seq_id" gff_file.gff`

Note: The sequence id must be the same in all files and must be exact as input provided by a user.

# Use Case

## Sars-CoV-2

### Extracting coordinates with changes

### Structuring changes for integration in a reference genome sequence

### Manual selection of changes

### Integration in a reference genome sequence

## HIV Drug Resistance

### Extracting coordinates with changes

### Structuring changes for integration in a reference genome sequence

### Manual selection of changes

### Integration in a reference genome sequence
