# Exploring M&Ms

M&Ms is a software thought to be user-friendly. Its aim is to generate microbial artificial communitities based on pragmatic ecological parameters such as richness, evenness, microdiversity, and source environment.

Hereafter, we show a representative command to run M&Ms:
    
    path/2/makemocks.py  -o T_Aquatic -m mock1 -N 1 -nASVs 2000 -H 4.5 -env Aquatic.Freshwaters -r 100000 --cpus 6

where:    
    -o is the name of the project    
    -m is the name of the mock community    
    -N is the number of samples    
    -nASVs are the number of individual taxa in the mock community    
    -H is the Shannon Diversity Index of the community    
    -env is the environment from which subset taxa    
    -r is the number of reads    
    --cpus are the number of threads    


Note that the name of the mock is different from the name of the project. First, M&Ms selects taxa and generates microdiversity, then, it assigns abundances for each taxa to generate the abundance profiles and the reads. As the first step is slower, the user can select a environment from which choose the taxa with their microdiversity and then, he/she could use these files as many times as he/she would want to build different mock communities with them, for instance, with the same reference files, he/she can create different mocks with one or more samples without repeating the taxa selection step.


Once the first stage has ended, the user could visualize selected taxa:    
![](https://github.com/ggnatalia/MMs/blob/images/Tax.png)

In addition, the distance matrix of all the sequences is:
![](https://github.com/ggnatalia/MMs/blob/images/distances.png)

Note that these graphs are in fact interactive (html format) so with the mouse is possible to click to see the axis and values of each point as well as to make zoom. Here a png image is shown.

Once that taxa selection has been made and microdiversity has been generated until complete the number of ASVs asked by the user, M&Ms undertakes the ASVs abundance distribution. M&Ms designs a lognormal curve to determine the abundance of each ASV in the mock community based on the Shannon Diversity Index provided by the user, the number of ASVs and the number of reads.

The structure of the output is the directory folder: *<project>*, in which the user can find the <project>.align, fasta and taxonomy files if they have been created from scratch. In the project folder, there are as many <mock> directories as the user wants, all of them build from the project.align file. These mock folders contains two directories: samples and checkDB. In the samples directory, you will find the fastq file with the reads per sample of the mock community. In the previous example, the file is: T_Aquatic.mock1.allsamples.100000-perfect-150r-200i.fastq

Finally, it provides tha real Shannon Index of the community:
![](https://github.com/ggnatalia/MMs/blob/images/T_Aquatic.mock1.shannonIndex.rank.png)

If you want to use the same sequences but more samples, you just must use the *--inputfile* flag with the align file created the first time you ran the project:

    makemocks.py  -o T_Aquatic -m mock2 -N 10 -nASVs 2000 -H 4.5 -r 100000 --cpus 6 --inputfile T_Aquatic.align

# Example 2: Choosing a different environment. Increasing the number of samples.

In this case, we have chosen other environment and more samples: 

    makemocks.py  -o T_Thermal -m mock1 -N 5 -nASVs 2500 -H 5.8 -env Thermal.Hydrothermal -r 100000 --cpus 6

![](https://github.com/ggnatalia/MMs/blob/images/T_Thermal.mock1.shannonIndex.rank.png)

But imagine, that you want to repeat this mock, with other values of InSilicoSeqs (for instance, read length 200 and insert size 200). You should use the flag *--repeat_InSilicoSeqs_autocomplete* and M&Ms handles it! 
 
    makemocks.py  -o T_Thermal -m mock1 -N 5 -nASVs 2500 -H 5.8 -env Thermal.Hydrothermal -r 100000 --cpus 6 --repeat_InSilicoSeqs_autocomplete --InSilicoparams 200 200


# Example 3: Random microbial communities (without taxa selection)

If you just decide not to select a environment or provide a list of sequences, M&Ms offers the option of building microbial mock communities randomly. Select the number of ASVs, reads and Shannon Index:

    makemocks.py -o T_Random -m mock1 -N 1 -nASVs 500 -H 3 -r 100000 --cpus 6

# Example 4: Generating long reads from nanopore technology

We have included the option of run NanoSim (Yang *et al*., 2017, https://github.com/bcgsc/NanoSim) to generate long reads from nanopore technology:

    makemocks.py -o T_Random.align -m mock2 -N 1 -nASVs 500 -H 3 -r 100000 --cpus 6 --Sim NanoSim --inputfile T_Random.align

# Example 5: Running a microbial mock community and generating both Illumina and Nanopore reads

We offer the user the possibility of running different simulators for the same microbial mock. For instance, we run the example 3 but this time using NanoSim instead InSilicoSeqs with the flag --repeat_previous_mock:

    python3 makemocks.py -o T_Random -m mock1 -N 1 -nASVs 500 -H 3 -r 100000 --cpus 20 --Sim NanoSim --inputfile T_Random.fasta --repeat_previous_mock

Note that this option is different from example 4. In example 4 we are generating anothe mock community directly with NanoSim and in example 5 we are running a previous community but choosing NanoSim as the sequencing simulator

# Example 6: Specifying which regions should be mutated

Although we simulate mutations in any position of the 16S rDNA sequence, we provide the user the option of select which regions have a higher mutation rate by supplying a file with defined regions (or providing a list with the regions: V1-V9) based on the sequence without gaps and each corresponding mutation rate:

    python3 makemocks.py -o T_Random2 -m mock1 -N 2 -nASVs 500 -H 3 -r 100000 --cpus 20 --by_region DB/variableRegions_Ecoli_Brosius1978.tsv  --just_taxa_selection

In this case, mutations will be in your defined regions.

If you want to have point mutations in any position of the sequence, but you want to give a higher probability to some regions, provide an analogous file with the mutation rate of those regions. Probabilities will be distribute according to it, and then, the difference until complete 1, will be distribute among the other positions:

    python3 makemocks.py -o T_Random3 -m mock1 -N 1 -nASVs 500 -H 3 -r 100000 --cpus 20 --by_region variableRegions.tsv --just_taxa_selection

# Example 7: Choosing one region of the 16S rRNA gen
This option is perfect if you do not want to work with the whole 16S rRNA sequence and just part of it. In this case, we have chosen V3 region through fixing the start/end positions based on the SILVA alignment (see for more info: https://github.com/ggnatalia/MMs/issues/2)

    python3 makemocks.py  -o R_V3V4 -m mock1 -N 1 -nASVs 1000 -H 4 -r 10000 --cpus 20 --start 6388 --end 25319

# Example 8: Select which positions should be mutated:
First determine most variable positions (higher than the cutoff) in your taxa for a particular rank level:

    python3 utils/entropy_positions.py -o entropy_taxa --rank genus -tx Salmonella --cutoff 0.2 --cpus 6

Then run M&Ms using the output of the previous command to make the mock microbial communitiy:

    python3 makemocks.py -o Salmonella -m mock1 -N 1 -nASVs 100 -H 3 -r 1000 --cpus 6 --force-overwrite --just_taxa_selection --rank genus -tx Salmonella --by_position entropy_taxa.txt

# Note:
Use this plot to select values of ASVs (number of Species), reads and Shannon and obtain the more accurate result according to your values:

![](https://github.com/ggnatalia/MMs/blob/images/READS_cutoff0.05.png)
