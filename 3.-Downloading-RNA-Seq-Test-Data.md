We are going to download some bulk RNA-Seq test data and learn how to decompress it. First we will create a place to store the data. 

Create a directory for the data we are going to download.
```
mkdir RNA_Seq
```
Now, go to the RNA_Seq directory you have created.
```
cd RNA_Seq
```
Now that we're in the correct directory, we will use the "curl" or "wget" command to download some bulk RNA-Seq test data.
```
curl http://genomedata.org/rnaseq-tutorial/HBR_UHR_ERCC_ds_5pc.tar --output HBR_UHR_ERCC_ds_5pc.tar
``` 
Let's take a look at this Unix command line.

The "curl" and "wget" commands are used to retrieve data from web sites. 

We can do as the instructions say...
```
curl --help
```
and see information on the usage of the curl command. 

Okay, moving on. Let's take a look at this command line. We know what curl means, how about the rest of it. The URL "http://genomedata.org/rnaseq-tutorial/HBR_UHR_ERCC_ds_5pc.tar" represents the "path" to this data. Paths are a very important concept in Unix. An incorrect path can result in frustrating "file not found" errors. 
```
curl http://genomedata.org/rnaseq-tutorial/HBR_UHR_ERCC_ds_5pc.tar --output HBR_UHR_ERCC_ds_5pc.tar
```
The path to the file "HBR_UHR_ERCC_ds_5pc.tar" is "genomedata.org/rnaseq-tutorial" which can be translated as "on the genomedata.org server, there is a directory (folder) named "rnaseq-tutorial" that contains the file HBR_UHR_ERCC_ds_5pc.tar". Notice how there are no blank spaces in the path name - Unix can not deal with spaces in file names, directories or paths. 

The last part of the command line is this
```
--output HBR_UHR_ERCC_ds_5pc.tar
```

What is happening here? We are specifying the name of the output file for the curl command. Will curl work without this? Let's give it a try. What happens? The curl command requires the "--output" flag to store the data. 

NOTE: you could name the output file anything...
```
--output anything.tar
```

but it really helps to give it a useful name, such as something based on the name of the file, like HBR_UHR_ERCC_ds_5pc.tar
```
curl http://genomedata.org/rnaseq-tutorial/HBR_UHR_ERCC_ds_5pc.tar --output HBR_UHR_ERCC_ds.5pc.tar
```

And that's the whole command line for downloading this data.

Okay, let's take a look at the file name "HBR_UHR_ERCC_ds_5pc.tar". What does the ".tar" extension mean? tar refers to "tape archive", and is the most commonly used Unix method to compress files. How do we deal with tar files? On a Unix system, we can decompress .tar files using the tar command, like this.
```
tar xvf filename.tar
```
So for our file, the command would be
```
tar xvf HBR_UHR_ERCC_ds_5pc.tar
```
What does "xvf" mean? If we check the "man" page for tar, we could find out...
```
man tar
```

"x" means - extract to disk from the tar (tape archive), 

"v" means - produce verbose output. When using this flag tar will list each file name as it is read from the tar (tape archive).

"f" (file) means read the tar (tape archive) from or to the specified file. 

You will sometimes see the command used this way with a "-" in front of the flags. 
```
tar -xvf filename.tar
```
OR
```
tar xvf filename.tar
``` 
Both of these notations produce the same results. 

There are also lots more flags that can be used - see the man page.

What happens when you run the tar command?
```
tar xvf HBR_UHR_ERCC_ds_5pc.tar
```

You should see each of the files listed as the tar is decompressed. There should be a total of 12 files in this tar. 
```
HBR_Rep1_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1.fastq.gz
HBR_Rep1_ERCC-Mix2_Build37-ErccTranscripts-chr22.read2.fastq.gz
HBR_Rep2_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1.fastq.gz
HBR_Rep2_ERCC-Mix2_Build37-ErccTranscripts-chr22.read2.fastq.gz
HBR_Rep3_ERCC-Mix2_Build37-ErccTranscripts-chr22.read1.fastq.gz
HBR_Rep3_ERCC-Mix2_Build37-ErccTranscripts-chr22.read2.fastq.gz
UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq.gz
UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read2.fastq.gz
UHR_Rep2_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq.gz
UHR_Rep2_ERCC-Mix1_Build37-ErccTranscripts-chr22.read2.fastq.gz
UHR_Rep3_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq.gz
UHR_Rep3_ERCC-Mix1_Build37-ErccTranscripts-chr22.read2.fastq.gz
```

Note that each file now has the extension .fastq.gz. What does this tell you about the files? They are fastq formatted files, and they are "zipped", which is another form of compression. Instead of "unzipping" all these files with the "gunzip" command, we can peek inside them with the "zcat" command. 
```
zcat UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq.gz | head -n 8
```
In this case, we are "piping" - with the pipe symbol "|", the results of the "zcat" command into the "head" command and selecting to see the top 8 lines of the file (-n 8). 

The results should show the top 8 lines of the ".fastq.gz" file, which consists of two fastq files (each fastq file has 4 lines). Something like this...
```
@HWI-ST718_146963544:8:1212:5958:93757/2
TTATGGGATTCGATCAACAGAGAGTAACAGAGTATTATTATGTTATTTTATTCTGTGTGTATTTGTCTATTACTGTACTTAAAATACCAAACGGGAGGGG
+
CCCFFFFFHHHHHJJJJJJJJJJJHIJJJJHICFGIIJJJIIIIJJJJJJHHJJJIJIJIJJJJJJJJJJJJJIJIJJJJJIJHHHHHHFFFFDDCDDDD
@HWI-ST718_146963544:7:2308:7250:88065/2
CTAGCATTCACATGCATGTTGCTACAGTACAATTGATTCATTAATTAACTTTAGCCAATTACTTAGTAAACTCAGGTCAACAAGAAAGGAGGCAATGCTT
+
@@@FDFFFHGHHGIFIIJGGGIJJGHJHGIJJGIEIJJIIIJEHGIGIJ>FHIJIGHIJIJJJJJJGIHJJJJIJJAHIJFIJIHHHHHFFFCDD>ACCD
```
(don't worry if your data is not exactly the same as the example)

Can you identify the key components of each read in the fastq file? (Read name, read sequence, and quality string)


Now, if you DID want to do the final decompression on these files, you would use the "gunzip" command.
```
gunzip UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq.gz
```
and we see the uncompressed file in the list.
```
UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq
```

Keep in mind however, that many of the downstream data analysis steps can be done on ".gz" compressed files, so no need to remove this final compression as it will just take up lots of space in your directories. 