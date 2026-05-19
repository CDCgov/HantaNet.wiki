# Analyze new hantavirus sequences using the pre-loaded reference dataset

1. Navigate to [https://cdcgov.github.io/HantaNet/](https://cdcgov.github.io/HantaNet/)

2. Select the segment for the new sequences (Small, Medium or Large) in order to load the reference gene module

![image](https://user-images.githubusercontent.com/33426295/151882413-2c5ff239-5013-4a02-bb3b-7f9cf6a95e84.png)


3. The reference 2D network is loaded (included the published sequence from the 2026 Andes ship outbreak, isolate ANDV/Switzerland/Hu-3337/2026)

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/511af79e-d267-4480-8a4a-a7c07fa43fac" />

4. On the main menu, click **File** and **Add Data** (options to download the reference metadata (*.csv*) and alignment (*.fas*) files are available)

![image](https://user-images.githubusercontent.com/33426295/151882845-c32eedec-6c2b-4cad-bbc5-2c732f13c4fe.png)

![Ref-files](https://user-images.githubusercontent.com/71835013/152055392-228fe2fe-1a85-47d3-a09a-6d0ec8bb22dc.png)


5. Download the aligned FASTA *.fas* file. Use a multiple sequence alignment tool like MAFFT to align the new sequences against the aligned reference FASTA _**(Currently, HantaNet doesn't include a multiple sequence alignment tool; new sequences must be aligned against the HantaNet's reference alignment before loading them into HantaNet for classification)**_

_**Refer to [Sequence Alignment Protocols](https://github.com/CDCgov/HantaNet/wiki/Sequence-Alignment-Protocols#aligning-sequences-using-mafft-multiple-alignment-using-fast-fourier-transform) for instructions on how to use MAFFT to align your sequences to the HantaNet's reference alignment**_
 
6. We recommend to use this [Metadata Template](https://github.com/CDCgov/HantaNet/wiki/Metadata-template-for-sequence-submission-and-standardization) to create the node file with your new sequence metadata (if available). Save metadata as *.csv* file before loading to HantaNet (the identifier under the *Accession_ID* field in the metadata file must match the sequence identifier in the FASTA file)

7. Repeat steps 1-4 to load the new aligned FASTA *.fas* and metadata *.csv* files. In the loading page, select **Node** for the metadata and **FASTA** for the alignment files

8. Once loaded, click **Launch**

9. You will see the network which includes your sequences; unpin nodes, re-scale the 2D network and pin nodes again

![Adding-new-seqs](https://user-images.githubusercontent.com/71835013/152056396-f1061056-9a06-4414-a5fb-30ae76966b66.png)


10. On the main menu, click **Settings** and adjust the *Filtering Threshold* (genetic distance) and additional parameters as needed

![Settings-Parameters](https://user-images.githubusercontent.com/71835013/152054780-aa98643c-9a68-4f90-9449-ebcf800db9a3.png)


11. Modify the **2D Network Settings** ![image](https://user-images.githubusercontent.com/71835013/185434415-41e2bb5d-67ab-4309-9cdc-12a1ccaed2f1.png) *(Nodes, Links, Network, Polygons)* as needed

![Network-Settings](https://user-images.githubusercontent.com/71835013/152055192-ede0ea61-953c-4f68-be73-cc3231eefd7d.png)


12. On the main menu, click **File** and **Save** to save the current view as a *.microbetrace* session file that can be shared and uploaded into MicrobeTrace or HantaNet

![Save-session-file](https://user-images.githubusercontent.com/71835013/152057788-80b444ad-987f-425f-a1b3-7e21eec60aaf.png)


13. Save customized settings as a *.microbetracestyle* file that can be uploaded onto the **Global Settings**- **Styling** menu to apply them on a new HantaNet session

![Save-style-file](https://user-images.githubusercontent.com/71835013/152058710-74d219d0-be84-4877-97ca-8b9e2f0a9cd8.png)


# Visualize and analyze phylogenetic trees

*You can load a phylogenetic tree in NEWICK format into HantaNet. If you would like to use the reference alignments available in HantaNet with your sequences to build a phylogenetic tree using the method of your choice, make sure the Accession IDs match in both the metadata and Newick files. The example below shows a phylogenetic tree built in MEGA using an M gene alignment of hantavirus reference and new sequences (the alignment was generated following the [Sequence Alignment Protocols](https://github.com/CDCgov/HantaNet/wiki/Sequence-Alignment-Protocols#aligning-sequences-using-mafft-multiple-alignment-using-fast-fourier-transform).)*

1. Navigate to [https://cdcgov.github.io/HantaNet/](https://cdcgov.github.io/HantaNet/)

2. Select the module (Small, Medium or Large) in order to load the reference gene module

![image](https://user-images.githubusercontent.com/33426295/151882413-2c5ff239-5013-4a02-bb3b-7f9cf6a95e84.png)


3. The reference 2D network is loaded

![image](https://user-images.githubusercontent.com/71835013/185438185-58169b29-319b-425c-9b09-bb3688f444cd.png)


4. On the main menu, click **File** and **Add Data**

![image](https://user-images.githubusercontent.com/33426295/151882845-c32eedec-6c2b-4cad-bbc5-2c732f13c4fe.png)


5. Load NEWICK file, select **Newick** in the loading page and click **Launch**.

![image](https://user-images.githubusercontent.com/71835013/185430655-8260477b-8e6e-4fc0-9d78-9ca3f9a941ab.png)


6. The 2D network default view is loaded.

![image](https://user-images.githubusercontent.com/71835013/185432373-962c7dc7-d4e5-4f22-98d5-c2dfa0d8cb9f.png)


7. On the main menu, click **View** and select *Phylogenetic Tree*.

![image](https://user-images.githubusercontent.com/71835013/185432695-6c391517-7e4d-41b9-a46d-f9f6c65661a0.png)


8. A new tab will open with the phylogenetic tree view. Use the **Tree View Settings** ![image](https://user-images.githubusercontent.com/71835013/185434415-41e2bb5d-67ab-4309-9cdc-12a1ccaed2f1.png) to customize the view.
![image](https://user-images.githubusercontent.com/71835013/185433721-3146093e-9243-4841-94e7-7f4122174c7d.png)

9. Continue data analysis or build a dashboard using additional views available in HantaNet (step 7).