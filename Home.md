![image](https://user-images.githubusercontent.com/33426295/150436851-c33d5a74-1de6-43e1-aab6-3558f14a8be2.png)

Welcome to the HantaNet wiki! [HantaNet](https://cdcgov.github.io/HantaNet) is a standalone Hantavirus data visualization engine, powered by MicrobeTrace. This site shows you a specific use-case scenario for [MicrobeTrace](https://github.com/CDCgov/MicrobeTrace/wiki), which is a free, secure web-browser based visualization tool that facilitates the integration and analysis of laboratory, epidemiological and sequence data.

[Hantaviruses](https://www.cdc.gov/hantavirus/) are RNA viruses with a segmented genome that are shed via urine, feces, and saliva from an infected animal host and spread to people via aerosolized virus-containing particles. Each hantavirus strain is predominantly associated with one rodent species or few closely related species. **Hantavirus Pulmonary Syndrome (HPS)** is a respiratory disease caused by "New World" hantaviruses (e.g. *Sin Nombre Virus*) and **Hemorrhagic Fever with Renal Syndrome (HFRS)** is caused by "Old World" hantaviruses (e.g. *Seoul Virus*). Studies have shown that "New World" and "Old World" hantaviruses are phylogenetically distinct. 

Please check out our [publication](https://www.mdpi.com/2546460) titled *HantaNet: A New MicrobeTrace Application for Hantavirus Classification, Genomic Surveillance, Epidemiology and Outbreak Investigations.* We also have a [HantaNet Tool Demonstration Video](https://www.youtube.com/watch?v=7j2KZ4tLStU) available.

## Polar Expedition Cruise Ship MV Hondius Andes Hantavirus Outbreak (April–May 2026)
As of May 11, 2026, there are four genome sequences available in [Pathoplexus.org](https://pathoplexus.org/andv/search?) (accessions PP_006WBLH.1, P_006W3U9.1, PP_006W6RC.2, PP_006WANE.1) under restricted use. The Hodcroft Lab has built phylogenies of the three gene segments in [Nextstrain.org](https://nextstrain.org/groups/hodcroftlab/andv/) including the outbreak sequences. A link to MicrobeTrace 2.0 is available under the ["View in other platforms"](https://microbetrace.cdc.gov/MicrobeTrace/?url=https:%2F%2Fnextstrain.org%2Fgroups%2Fhodcroftlab%2Fandv%2FS) tab at the bottom of the built page. The network below was generated using MicrobeTrace 2.0 from the hantavirus S segment tree and was modified to show the minimum spanning tree, with recent Andes virus sequences from the outbreak highlighted as green nodes and overlaid on a map. 

<img width="920" height="329" alt="Hanta-ship-outbreak_S_Nextstrain" src="https://github.com/user-attachments/assets/eac1f3fa-86df-4774-b1e8-2dd9723750e0" />

## HantaNet Global Visitors
[![This Tableau dashboard visually represents visitor and user counts for the HantaNet website since 2022. A user is defined as a visitor who completed at least one session lasting 10 seconds or more within the specified time period. Unique visitors are individuals who accessed the website at least once, regardless of usage. Total visitors include both new and returning visitors. The bar chart displays yearly HantaNet visitors from 2022 to 2026. Orange bars indicate unique visitors, while teal bars represent total visitors. The heatmap shows total visitors and users by country and state. A teal gradient represents visitor density at the country level, while orange circles indicate state or province-level data. Darker orange circles mark areas with fewer unique visitors, and lighter orange circles highlight regions with higher numbers of unique visitors.](https://public.tableau.com/static/images/Ha/HantaNetGlobalVisitors/HNGlobalUsers/1_rss.png?v=2)](https://public.tableau.com/views/HantaNetGlobalVisitors/HNGlobalUsers)

_As of June 2026, HantaNet has received more than 1.2K visitors, including over 900 active users and 1.4K site visits. During the first two weeks of May 2026, the platform experienced a surge in activity from users in more than 70 countries, likely driven by the ongoing [Andes hantavirus outbreak](https://www.who.int/emergencies/disease-outbreak-news/item/2026-DON599), which began in April 2026. The bar chart shows annual visitor counts from 2022 through 2026. Click the image to open the published dashboard in Tableau Public and explore total counts of visitors and users._

**Scope:** Web platform for hantavirus data analysis and visualization to improve domestic hantavirus surveillance, standardize and modernize diagnostics, case reporting and data sharing between the CDC and external partners.

**HantaNet features:**

* Pre-loaded nucleotide sequence reference sets for each gene segment (Small, Medium and Large)
* Open-reading frame; stop codon removed
* Collection dates of reference sequences: 1982-2026 (included the published sequence from the 2026 Andes ship outbreak, isolate ANDV/Switzerland/Hu-3337/2026)
* Datasets contain viral sequences of animal and human origin

**What you can do:**

* Download the Hantavirus S, M and L gene segment reference dataset to use as a [template for building your own alignments](https://github.com/CDCgov/HantaNet/wiki/Sequence-Alignment-Protocols), then re-upload into HantaNet
* [Subtype and classify your hantavirus sequences](https://github.com/CDCgov/HantaNet/wiki/Using-HantaNet#analyze-new-hantavirus-sequences-using-the-pre-loaded-reference-dataset)
* [Network or phylogenetic tree visualization of your data](https://github.com/CDCgov/HantaNet/wiki/Using-HantaNet#visualize-and-analyze-phylogenetic-trees)
* Overlay molecular and epidemiological links
* Visualize spatiotemporal distribution of hantaviruses

***HantaNet Project Contacts:*** *Roxana Cintron (vrw7@dc.gov), Shannon Whitmer (evk3@cdc.gov),
                                  Joel Montgomery (ztq9@cdc.gov), Bill Switzer (bis3@cdc.gov)*