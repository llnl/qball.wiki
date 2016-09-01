Qball input files are based on commands. Commands are executed in the sequence they appear on the input files. If Qball encounters an unknown command in the input file, it assumes it is the name of an input file that should be immediately executed. Some input is controlled by variables, the value of this variables can be defined by the <tt>set</tt> command. You can find a summary of the commands and variables [[here|Input commands]].

We will now generate a basic Qball input file. First we define the simulation cell by setting the <tt>cell</tt> variable:

       set cell 20 0 0 0 20 0 0 0 20

The values are the cell vectors in atomic units.

