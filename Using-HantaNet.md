### Classify new hantavirus sequences using the pre-loaded reference dataset

1. Navigate to [https://cdcgov.github.io/HantaNet/](https://cdcgov.github.io/HantaNet/)

2. Select the segment for the new sequences (Small, Medium or Large) in order to load the reference gene module

![image](https://user-images.githubusercontent.com/33426295/151882413-2c5ff239-5013-4a02-bb3b-7f9cf6a95e84.png)

3. The reference network is loaded

![image](https://user-images.githubusercontent.com/33426295/151882536-146ba898-a551-4a3e-987a-3edf43211199.png)

4. On the main menu, click **File** and **Add Data**

![image](https://user-images.githubusercontent.com/33426295/151882845-c32eedec-6c2b-4cad-bbc5-2c732f13c4fe.png)

5. Download the reference metadata *.csv* and aligned FASTA *.fas* files
![image]

6. Add the new sequence information to the reference metadata *.csv* file and save with a new filename **_(Requires the addition of the new sequence identifier under the *Accession_ID* field but adding information to the other fields is optional; recommended to add additional features to the new sequences in the network visualizations)_**

7. Convert the aligned reference FASTA *.fas* to a *.txt* file and save the new sequences in FASTA format as a separate *.txt* file with new filename **_(Recommend *.txt* file extension to align sequences using MAFFT)_**

8. Use a multiple sequence alignment tool like MAFFT to align new sequences against the aligned reference FASTA file previously saved as *.txt* _**(Currently, HantaNet doesn't include a multiple sequence alignment tool; new sequences must be aligned against the HantaNet's reference alignment before loading them into HantaNet)**_

_**Refer to [Sequence Alignment Protocols](https://github.com/CDCgov/HantaNet/wiki/Sequence-Alignment-Protocols#aligning-sequences-using-mafft-multiple-alignment-using-fast-fourier-transform) for instructions on how to use MAFFT to align your sequences against the HantaNet's reference alignment**_

9. If needed, repeat steps 1-4 to load the new fasta alignment *.fas* and metadata *.csv* files _**(New metadata files are recommended to add additional features to the new sequences in the network visualizations but not required for classification)**_

10. Once loaded, hit **Launch**
