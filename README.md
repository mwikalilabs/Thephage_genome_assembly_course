# Thephage_genome_assembly_course

Getting the reads from SRA or ENA
RUN=SRR28477793
echo $RUN

Confirm before downloading --Ask ENA what this run contains: 
#curl -sS "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=$RUN&result=read_run&fields=instrument_model,library_layout,read_count,base_count,fastq_ftp,fastq_md5&format=tsv"

1.To download from ENA :
#curl -sS "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=$RUN&result=read_run&fields=fastq_ftp&format=tsv" \
  | tail -1 \
  | cut -f2 \
  | tr ';' '\n' \
  | sed 's|^|https://|' \
  > urls.txt
cat urls.txt
wget -i urls.txt

To download from SRA instead:
prefetch $RUN
fasterq-dump --split-files $RUN
gzip ${RUN}_1.fastq ${RUN}_2.fastq


2.Read statistics with SeqFu
seqfu stats ${RUN}_1.fastq.gz ${RUN}_2.fastq.gz


3.Trimming with fastp
fastp \
  -i ${RUN}_1.fastq.gz -I ${RUN}_2.fastq.gz \
  -o trimmed_1.fastq.gz -O trimmed_2.fastq.gz \
  --detect_adapter_for_pe \    #works out the adapter sequence itself
  --length_required 50 \       #throws away reads shorter than 50 bases after trimming
  --thread 4 \
  --html fastp.html --json fastp.json

#Opening the fastp report
Windows/WSL: cp fastp.html /mnt/c/Users/YOUR_NAME/Downloads/ then open it from Windows.
macOS: open fastp.html
Linux desktop: xdg-open fastp.html

4.Assembly
shovill \
  --outdir assembly \
  --R1 reads/trimmed_1.fastq.gz \
  --R2 reads/trimmed_2.fastq.gz \
  --depth 150 \       # randomly keep ~150× reads, throw away the rest (faster + cleaner assembly)
  --cpus 4

#What Shovill produces;
contigs.fa your assembly --this is the output of the whole module.
contigs.gfa the assembly graph --how the pieces connect, including connections the assembler could not resolve.
shovill.log  --summary of everything , including how many reads were kept and which assembler settings were used, is the record of how this genome was made.
spades.fasta --the raw assembler output before Shovill’s clean-up.(Ignore it unless something looks wrong)

#Read the assembly properly
seqfu stats assembly/contigs.fa
## look at the contig headers, which carry length and coverage:
grep ">" assembly/contigs.fa

## to look at the assembly graph --use Bandage(https://rrwick.github.io/Bandage/) 

a)check if its really a phage genome?
##Is it supported by the data? Put the reads back on it and look at the coverage.
minimap2 -ax sr phage_raw.fasta \        #tells minimap2 that these are short paired reads
  reads/trimmed_1.fastq.gz reads/trimmed_2.fastq.gz \
  | samtools sort -o mapped.bam          # writes a BAM file  a compressed, sorted record of where every read landed.
samtools index mapped.bam

#How many reads belong to your phage
samtools flagstat mapped.bam
--the result; Look for the line ending in mapped (…%)
 to read that percentage:
Above 90%  a clean phage preparation --Nearly everything sequenced was the phage.
50–90%  a substantial amount of something else, usually host DNA --Not a problem for the genome itself, but worth knowing.
Below 50%  most of your sequencing was not this phage

#Coverage along the genome
samtools coverage mapped.bam
##The columns to read are covbases (how many positions have at least one read), coverage (that as a percentage), and meandepth. Anything below 100% coverage means part of your own assembly has no read support at all, which should not happen and needs explaining.

#look position by position:
samtools depth -a mapped.bam > depth.tsv
less depth.tsv
#Result :Three columns: sequence name, position, and how many reads cover it.

b)Ask CheckV







