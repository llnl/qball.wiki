Qball input files are based on commands. Commands are executed in the sequence they appear on the input files. If Qball encounters an unknown command in the input file, it assumes it is the name of an input file that should be immediately executed. Some input is controlled by variables, the value of this variables can be defined by the <tt>set</tt> command. You can find a summary of the commands and variables [[here|Input commands]].

We will now generate a basic Qball input file. First we define the simulation cell by setting the <tt>cell</tt> variable:

     set cell 15 0 0 0 15 0 0 0 15

The values are the cell vectors in atomic units (bohr). 

Now we need to define the species using the <tt>species</tt> command

     species hydrogen H_PBE.xml

The first argument is the name of the species, that will be used later to define the coordinates, and the second one is the name of a pseudopotential file. Qball uses its own pseudopotential format. You can download the file [here](https://raw.githubusercontent.com/LLNL/qball/master/examples/sih4/H_PBE.xml).

Now we need to add the actual atoms using the <tt>atom</tt> command

     atom H1 hydrogen 0.0 0.0 0.0

The first argument is the name of the atom, it must be unique for each atom. The second argument is the name of the species, declared previously using <tt>species</tt>. The next three numbers are the position of the atom in the cell. The value is in atomic units (Bohr).

Optionally, you can add the velocity of the atom as another three numbers (in atomic units, Bohr*hbar/Hartree).

Next, we define the size of the plane-wave basis by setting the energy cutoff using the <tt>ecut</tt> variable

     set ecut 30

The value is expected in Rydberg atomic units.

Now we specify the optimization method, or eigensolver, for the electronic wave-functions. In this case we use the preconditioned steepest descent (PSD) method

     set wf_dyn PSD

We also specify the cutoff for the preconditioner (in Rydberg)

     set ecutprec 4


     set threshold_scf 1e-9 10


We have now set all the values 

     randomize_wf

     run 0 100

