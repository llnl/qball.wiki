Author: Jane E. Herriman

You may want to take a look at the ground state [tutorial] (https://github.com/LLNL/qball/wiki/Tutorial-Ground-State) to familiarize yourself with Qb@ll input variables before doing this tutorial.

## Goal of this tutorial

In this tutorial, we will see how to do kpoint convergence testing. The system with which we will be working is cubic, so our mesh will have the same number of kpoints along each reciprocal space lattice vector. That means we want to find the smallest value N such that the calculated energy of our system is not significantly different for a (N x N x N) mesh and a (M x M x M) mesh where M > N.

We've pre-generated some equipartitioned kpoint meshes for you to work with. You can find them in the Appendix below, along with an example of how to pick a kpoint mesh for a non-cubic system.

## Creating the input file

Create an empty text file to use as your input file. We suggest you call it `GaAs.i`





### Defining the system

We will be using a primitive cell of GaAs in this tutorial. The commands below provide information about this system, such as the geometry of a GaAs primitive cell, and should be included in your input file.

You will want to define the lattice vectors of your cell. Recall that units are in Bohr radii (a.u.).

     set cell 0.00000 3.30000 3.30000 3.30000 0.00000 3.30000 3.30000 3.30000 0.0000

Next, define the atomic species present in your cell -- create an association between an xml file containing all information that describes this particular species (including pseudopotential information) and an alias for the species. The xml files listed below can be found [here]
(https://raw.githubusercontent.com/LLNL/qball/master/examples/tutorial/pseudos/As_HSCV_PBE-1.0.xml) and [here](https://raw.githubusercontent.com/LLNL/qball/master/examples/tutorial/pseudos/Ga_HSCV_PBE-1.0.xml).

     species Gallium Ga_HSCV_PBE-1.0.xml
     species Arsenic As_HSCV_PBE-1.0.xml

Define the atoms in the unit cell and their positions (in a.u.).

     atom Ga1 Gallium 0.0000 0.0000 0.0000
     atom As1 Arsenic 1.6500 1.6500 1.6500

### Other important parameters



## Appendix

### Kpoint meshes

Below are provided lists of coordinates that define equipartitioned meshes in reciprocal space for a primitive cell of zinc blende GaAs. Each coordinate comes with an associated weight.

Coordinates for a 1x1 mesh:

     kpoint 0.00000000000 0.00000000000 0.00000000000 1.0000000000000

Coordinates for a 2x2 mesh:

     kpoint -0.250000  -0.250000  -0.250000  0.125000
     kpoint -0.250000  -0.250000   0.250000  0.375000
     kpoint -0.250000   0.250000   0.250000  0.375000
     kpoint  0.250000   0.250000   0.250000  0.125000

Coordinates for a 3x3 mesh:

     kpoint -0.333333  -0.333333  -0.333333  0.148148
     kpoint -0.333333  -0.333333   0.000000  0.222222
     kpoint -0.333333  -0.333333   0.333333  0.444444
     kpoint -0.333333   0.000000   0.000000  0.148148
     kpoint  0.000000   0.000000   0.000000  0.037037

Coordinates for a 4x4 mesh:

     kpoint -0.375000  -0.375000  -0.375000  0.015625
     kpoint -0.375000  -0.375000  -0.125000  0.046875
     kpoint -0.375000  -0.375000   0.125000  0.046875
     kpoint -0.375000  -0.375000   0.375000  0.046875
     kpoint -0.375000  -0.125000  -0.125000  0.046875
     kpoint -0.375000  -0.125000   0.125000  0.093750
     kpoint -0.375000  -0.125000   0.375000  0.093750
     kpoint -0.375000   0.125000   0.125000  0.046875
     kpoint -0.375000   0.125000   0.375000  0.093750
     kpoint -0.375000   0.375000   0.375000  0.046875
     kpoint -0.125000  -0.125000  -0.125000  0.015625
     kpoint -0.125000  -0.125000   0.125000  0.046875
     kpoint -0.125000  -0.125000   0.375000  0.046875
     kpoint -0.125000   0.125000   0.125000  0.046875
     kpoint -0.125000   0.125000   0.375000  0.093750
     kpoint -0.125000   0.375000   0.375000  0.046875
     kpoint  0.125000   0.125000   0.125000  0.015625
     kpoint  0.125000   0.125000   0.375000  0.046875
     kpoint  0.125000   0.375000   0.375000  0.046875
     kpoint  0.375000   0.375000   0.375000  0.015625

Coordinates for a 5x5 mesh:

     kpoint -0.400000  -0.400000  -0.400000  0.032000
     kpoint -0.400000  -0.400000  -0.200000  0.096000
     kpoint -0.400000  -0.400000   0.000000  0.048000
     kpoint -0.400000  -0.400000   0.200000  0.096000
     kpoint -0.400000  -0.400000   0.400000  0.096000
     kpoint -0.400000  -0.200000  -0.200000  0.096000
     kpoint -0.400000  -0.200000   0.000000  0.096000
     kpoint -0.400000  -0.200000   0.200000  0.192000
     kpoint -0.400000   0.000000   0.000000  0.032000
     kpoint -0.400000   0.000000   0.200000  0.096000
     kpoint -0.200000  -0.200000  -0.200000  0.032000
     kpoint -0.200000  -0.200000   0.000000  0.048000
     kpoint -0.200000   0.000000   0.000000  0.032000
     kpoint  0.000000   0.000000   0.000000  0.008000

Coordinates for a 6x6 mesh:

     kpoint -0.416667  -0.416667  -0.416667  0.004630
     kpoint -0.416667  -0.416667  -0.250000  0.013889
     kpoint -0.416667  -0.416667  -0.083333  0.013889
     kpoint -0.416667  -0.416667   0.083333  0.013889
     kpoint -0.416667  -0.416667   0.250000  0.013889
     kpoint -0.416667  -0.416667   0.416667  0.013889
     kpoint -0.416667  -0.250000  -0.250000  0.013889
     kpoint -0.416667  -0.250000  -0.083333  0.027778
     kpoint -0.416667  -0.250000   0.083333  0.027778
     kpoint -0.416667  -0.250000   0.250000  0.027778
     kpoint -0.416667  -0.250000   0.416667  0.027778
     kpoint -0.416667  -0.083333  -0.083333  0.013889
     kpoint -0.416667  -0.083333   0.083333  0.027778
     kpoint -0.416667  -0.083333   0.250000  0.027778
     kpoint -0.416667  -0.083333   0.416667  0.027778
     kpoint -0.416667   0.083333   0.083333  0.013889
     kpoint -0.416667   0.083333   0.250000  0.027778
     kpoint -0.416667   0.083333   0.416667  0.027778
     kpoint -0.416667   0.250000   0.250000  0.013889
     kpoint -0.416667   0.250000   0.416667  0.027778
     kpoint -0.416667   0.416667   0.416667  0.013889
     kpoint -0.250000  -0.250000  -0.250000  0.004630
     kpoint -0.250000  -0.250000  -0.083333  0.013889
     kpoint -0.250000  -0.250000   0.083333  0.013889
     kpoint -0.250000  -0.250000   0.250000  0.013889
     kpoint -0.250000  -0.250000   0.416667  0.013889
     kpoint -0.250000  -0.083333  -0.083333  0.013889
     kpoint -0.250000  -0.083333   0.083333  0.027778
     kpoint -0.250000  -0.083333   0.250000  0.027778
     kpoint -0.250000  -0.083333   0.416667  0.027778
     kpoint -0.250000   0.083333   0.083333  0.013889
     kpoint -0.250000   0.083333   0.250000  0.027778
     kpoint -0.250000   0.083333   0.416667  0.027778
     kpoint -0.250000   0.250000   0.250000  0.013889
     kpoint -0.250000   0.250000   0.416667  0.027778
     kpoint -0.250000   0.416667   0.416667  0.013889
     kpoint -0.083333  -0.083333  -0.083333  0.004630
     kpoint -0.083333  -0.083333   0.083333  0.013889
     kpoint -0.083333  -0.083333   0.250000  0.013889
     kpoint -0.083333  -0.083333   0.416667  0.013889
     kpoint -0.083333   0.083333   0.083333  0.013889
     kpoint -0.083333   0.083333   0.250000  0.027778
     kpoint -0.083333   0.083333   0.416667  0.027778
     kpoint -0.083333   0.250000   0.250000  0.013889
     kpoint -0.083333   0.250000   0.416667  0.027778
     kpoint -0.083333   0.416667   0.416667  0.013889
     kpoint  0.083333   0.083333   0.083333  0.004630
     kpoint  0.083333   0.083333   0.250000  0.013889
     kpoint  0.083333   0.083333   0.416667  0.013889
     kpoint  0.083333   0.250000   0.250000  0.013889
     kpoint  0.083333   0.250000   0.416667  0.027778
     kpoint  0.083333   0.416667   0.416667  0.013889
     kpoint  0.250000   0.250000   0.250000  0.004630
     kpoint  0.250000   0.250000   0.416667  0.013889
     kpoint  0.250000   0.416667   0.416667  0.013889
     kpoint  0.416667   0.416667   0.416667  0.004630

Coordinates for a 7x7 mesh:

     kpoint -0.428571  -0.428571  -0.428571  0.011662
     kpoint -0.428571  -0.428571  -0.285714  0.034985
     kpoint -0.428571  -0.428571  -0.142857  0.034985
     kpoint -0.428571  -0.428571   0.000000  0.017493
     kpoint -0.428571  -0.428571   0.142857  0.034985
     kpoint -0.428571  -0.428571   0.285714  0.034985
     kpoint -0.428571  -0.428571   0.428571  0.034985
     kpoint -0.428571  -0.285714  -0.285714  0.034985
     kpoint -0.428571  -0.285714  -0.142857  0.069971
     kpoint -0.428571  -0.285714   0.000000  0.034985
     kpoint -0.428571  -0.285714   0.142857  0.069971
     kpoint -0.428571  -0.285714   0.285714  0.069971
     kpoint -0.428571  -0.285714   0.428571  0.069971
     kpoint -0.428571  -0.142857  -0.142857  0.034985
     kpoint -0.428571  -0.142857   0.000000  0.034985
     kpoint -0.428571  -0.142857   0.142857  0.069971
     kpoint -0.428571   0.000000   0.000000  0.011662
     kpoint -0.428571   0.000000   0.142857  0.034985
     kpoint -0.428571   0.000000   0.285714  0.034985
     kpoint -0.428571   0.285714   0.285714  0.034985
     kpoint -0.285714  -0.285714  -0.285714  0.011662
     kpoint -0.285714  -0.285714  -0.142857  0.034985
     kpoint -0.285714  -0.285714   0.000000  0.017493
     kpoint -0.285714  -0.142857  -0.142857  0.034985
     kpoint -0.285714  -0.142857   0.000000  0.034985
     kpoint -0.285714   0.000000   0.000000  0.011662
     kpoint -0.142857  -0.142857  -0.142857  0.011662
     kpoint -0.142857  -0.142857   0.000000  0.017493
     kpoint -0.142857   0.000000   0.000000  0.011662
     kpoint  0.000000   0.000000   0.000000  0.002915

### Some notes about kpoints

The densities of kpoints along each reciprocal space basis vector should be equivalent, or approximately equivalent. When working with a cubic lattice, this is relatively straight-forward: we can simply use an equipartitioned (N x N x N) mesh in reciprocal space.

How should our mesh of kpoints change for a lower symmetry lattice, i.e. one that is non-cubic? Let's call the basis vectors used to describe our lattice are <b><i>a</i></b>, <b><i>b</i></b>, and <b><i>c</i></b>. In reciprocal space, the lengths of the corresponding vectors are |<sup>1</sup>&frasl;<sub><b><i>a</i></b></sub>|, |<sup>1</sup>&frasl;<sub><b><i>b</i></b></sub>|, and |<sup>1</sup>&frasl;<sub><b><i>c</i></b></sub>|. To ensure equal densities of kpoints along each reciprocal space basis vector, we want to choose a (U x V x W) mesh in reciprocal space such that |<sup>U</sup>&frasl;<sub><b><i>a</i></b></sub>| == |<sup>V</sup>&frasl;<sub><b><i>b</i></b></sub>| == |<sup>W</sup>&frasl;<sub><b><i>c</i></b></sub>|. 

Here's a quick example:
Let's say we're working with a unit cell of an orthorhombic lattice. In this particular orthorhombic lattice, <b><i>b</i></b> == <b><i>c</i></b> == <b><i>2a</i></b>. Substituting into one of the equations above, |<sup>U</sup>&frasl;<sub><b><i>a</i></b></sub>| == |<sup>V</sup>&frasl;<sub><b><i>2a</i></b></sub>| == |<sup>W</sup>&frasl;<sub><b><i>2a</i></b></sub>|. This means that 2U == V == W. You'll therefore want to use reciprocal space meshes of the form (U x 2U x 2U) for this system.

This should by no means be taken as an introduction to reciprocal/fourier space. If you're unfamiliar with the above concepts, you may want to check out an introductory text in solid state physics such as [Kittel](https://www.amazon.com/Introduction-Solid-Physics-Charles-Kittel/dp/047141526X/ref=sr_1_1?s=books&ie=UTF8&qid=1477527221&sr=1-1&keywords=kittel+solid+state+physics).
