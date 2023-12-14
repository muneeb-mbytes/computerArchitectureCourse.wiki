### SEED NUMBER
* Seed number is the value given while randomization saying that for particular seed the values of randomize variables should not change.

* No matter how many times you compile and run the file ,same random values are given .

### There are 2 ways to set the random seed number  

1. Pass the seed into the first $urandom(seed) or $random(seed)  call. 

2. Using the simulator's command-line.

    * In case of Mentor Graphics Questa it is -sv_seed <value>

    * In case of Synopsys VCS this is +ntb_random_seed<value>


