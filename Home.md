This is a *k*-mer counter toolkit that can be used to analyze and compare k-mers produced from genomes. It includes these functions as follows:
# Count the base number.
[`Length.py`](https://github.com/Yuan-KK/Assignment/blob/main/LENGTH.py) is a program to count how many DNA bases in a `.fasta` file.

**Usage:**
```sh
python LENGHT.py -i read.fasta
```
**Example:**
```sh
$ python LENGTH.py -i ~/python/test/EcoliK12.fasta 
4641652
```
# Get the complementary strand.
“COMPLEMENT” to output the complementary strand of the DNA sequence
# *K*-mer counter
*K*-mers are substrings of length *k* contained within a biological sequence. *K*-mers analysis is ubiquitous in biological sequence analysis and is among the first steps of processing pipelines for a wide spectrum of applications, including de novo assembly, error correction, repeat detection, genome comparison, digital normalization, RNA-seq quantification, metagenomic reads classification and binning, fast search-by-sequence over large high-throughput sequencing repositories.
[`kmers_counter.py`](https://github.com/Yuan-KK/Assignment/blob/main/kmers_counter.py)
### *K* = 2
### *K* = 3
# [MinHash](https://github.com/Yuan-KK/Assignment/wiki/MinHash)