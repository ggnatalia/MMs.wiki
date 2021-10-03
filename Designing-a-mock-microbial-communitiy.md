There can be different resons for the creation of artificial microbial communities. But, at least in our case, the most common is to test your own/existing software to understand how it is working and identify potential biases when you apply it to real data.

Here, we intend to show how to generate different mock communities that can be used in different stages of software development:

1. Create simplified mock communities to help you to develop your code

         makemocks.py -o Random_Mock -m mock1 -N 1 -nASVs 500 -H 3 -r 10000 --cpus 12

2. Increase the number of samples of the same artificial community to test multisample scritps

         makemocks.py -o Random_Mock -m mock2 -N 5 -nASVs 500 -H 3 -r 10000 --cpus 12

3. Increase the complexity of the mock community increasing the number of ASVs:

         makemocks.py -o Random_Mock -m mock1 -N 1 -nASVs 1000 -H 3 -r 10000 --cpus 12

4. Try the software in a mock communitity from a particular environment

         makemocks.py  -o Aquatic -m mock1 -N 1 -nASVs 2000 -H 4.5 -env Aquatic.Freshwaters -r 100000 --cpus 12


