# Using M&Ms

M&Ms is a software thought to be user-friendly. Its aim is to generate microbial artificial communitities based on pragmatic ecological parameters such as richness, evenness, microdiversity, and source environment.

Hereafter, we show a representative command to run M&Ms:
    
    path/2/makemocks.py  -o S1000_H5_AquaFresh -m mock1 -N 1 -nASVs 1000 -H 5 -env Aquatic.Freshwaters -r 100000 --cpus 18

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
![](https://github.com/ggnatalia/MMs/blob/images/taxonomy.png)

In addition, the distance matrix of all the sequences is:
![](https://github.com/ggnatalia/MMs/blob/images/distances.png)

Note that these graphs are in fact interactive (html format) so with the mouse is possible to click to see the axis and values of each point as well as to make zoom. Here a png image is shown.


Will continue...




 
