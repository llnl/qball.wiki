<h2> Units </h2>

Qball asks the user to provide explicitly the units for commands and variables. This makes the input file more readable and less likely to have errors.

<h2>Basic Commands</h2>
<p>These commands are used to set the basic system details, such as atomic positions, pseudopotentials, and electronic wavefunction properties and convergence.</p>
<table>
<tbody>
<tr>
<th>Command</th>
<th>Description</th></tr>

<tr>
<td>set cell</td>

<td>The cell variable defines the periodic simulation box.&nbsp; Nine arguments define the three cell vectors; they must be followed by units of length in which the values are given.

<pre>Syntax: 
set cell <span class="confluence-link">[a0 vector]</span> <span class="confluence-link">[a1 vector]</span> <span class="confluence-link">[a2 vector]</span></pre>

<pre>Example:
set cell 1 0 0 0 1 0 0 0 1 bohr</pre>

</td></tr>

<tr>
<td>species</td>
<td>The species command associates a species name with a given pseudopotential file.&nbsp;

<pre>Syntax: 
species [species name] [xml filename] </pre>

<pre>Example:
species hydrogen hydrogen.xml </pre>

</td></tr>

<tr>
<td>atom </td>
<td>The atom command defines a specific instance of a particular species (predefined with the species command) with a unique atom name, and the three coordinates of the position followed by its units. The velocity can also be specified in with four additional arguments (the three values and the units).

<pre>Syntax: 
atom [atom name] [species name] [position vector] [position units] [velocity vector and units (optional)]
</pre>

<pre>Examples:
atom H1 hydrogen 0.0 0.0 0.0 angstrom
atom C3 carbon   2.0 0.0 0.0 bohr 0.0 0.0 0.0 atomicvelocity
</pre>

</td></tr>

<tr>
<td>set nrowmax </td>
<td>The nrowmax variable defines the shape of the 2D MPI task distribution, which can significantly affect the performance and time to solution.&nbsp; The optimal value can depend on many factors, including number of atoms, type of pseudopotentials and number of MPI tasks, so it is often worth running several short test runs with different values.&nbsp; A good starting point is a large fraction of the total number of MPI tasks, e.g. 1/4 or 1/8.&nbsp; The default value is 32.

<pre>Syntax:
set nrowmax [value]</pre>

<pre>Example:
set nrowmax 32</pre>

</td></tr>


<tr>
<td>set ecut </td>
<td>The ecut variable defines the wavefunction basis, the value must be followed by its units in dimensions of energy.

<pre>Syntax:
set ecut units</pre>

<pre>Example:
set ecut 50 rydberg</pre>

</td></tr>


<tr>
<td colspan="1">set xc</td>
<td colspan="1">
<p>The xc variable sets the exchange-correlation functional.&nbsp; Valid options are:</p>
<ul>
<li>LDA:&nbsp; Ceperley-Alder local density approximation functional, parameterized by Perdew and Zunger.</li>
<li>PBE:&nbsp; Perdew&ndash;Burke&ndash;Ernzerhof generalized gradient approximation functional.</li>
<li>BLYP:</li>
<li>PBEsol:</li>
<li>PBErev:</li></ul>

<pre>Syntax:
set xc [exchange-correlation functional]</pre>

<pre>Example:
set xc LDA</pre>

</td></tr>


<tr>
<td colspan="1">set spin</td>
<td colspan="1">The spin variable enables a spin-polarized calculation in which up electrons and down electrons are represented separately.&nbsp; This doubles the computational cost of the calculation, but should scale perfectly due to the weak coupling between the two spin channels. Therefore doubling the number of cores should give the spin polarized case the same time to solution as the spin unpolarized case.&nbsp; delta_spin = 1.0 corresponds to promoting one electron from the down channel to the up channel.&nbsp; delta_spin = 0.0 should give identical results to the unpolarized case.

<pre>Syntax:
set spin [delta spin]</pre>

<pre>Example:
set spin 1.0</pre>

</td></tr>


<tr>
<td>set wf_dyn</td>
<td>
<p>The wf_dyn variable defines the method used to relax or evolve the electronic wavefunction.&nbsp; Options include:</p>
<ul>
<li>LOCKED:&nbsp; do not allow the wavefunction to change</li>
<li>SD:&nbsp; simple steepest descent</li>
<li>PSD:&nbsp; preconditioned steepest descent</li>
<li>PSDA:&nbsp; preconditioned steepest descent with Anderson acceleration</li>
<li>MD:&nbsp; Car-Parrinello</li>
<li>JD:&nbsp; Jacobi-Davidson</li>
<li>TDEULER:&nbsp;</li>
<li>SOTD:</li>
<li>SORKTD:Time-dependent propagation with second order Runge-Kutta </li>
<li>FORKTD: Time-dependent propagation with classical fourth order Runge-Kutta </li>
<li>ETRS: Time-dependent propagation with Enforced Time Reversal Symmetry </li></ul>
<p>See <ac:link><ri:page ri:content-title="Tips for wavefunction convergence" /><ac:plain-text-link-body><![CDATA[the page on converging the wavefunction]]></ac:plain-text-link-body></ac:link> for further information on when and how to use the different algorithms.</p>



<pre>Syntax:
set wf_dyn [method name]</pre>

<pre>Example:
set wf_dyn ETRS</pre>

</td></tr>


<tr>
<td>set nempty</td>
<td>The nempty variable sets the number of unoccupied states.&nbsp; The default value is zero, i.e. only occupied valence orbitals are included with equal occupation (2 for spin-unpolarized calculations, 1 for spin-polarized).&nbsp; Partial occupation of empty states can be set with the fermi_temp variable.
Note: Using PSDA for wavefunction dynamics will not work when the system has unoccupied states.


<pre>Syntax:
set nempty [# of empty states]</pre>

<pre>Example:
set nempty 10</pre>

</td></tr>


<tr>
<td>set fermi_temp</td>
<td>The fermi_temp variable defines the occupation of states using a Fermi-Dirac distribution.&nbsp; Metallic systems require empty states and smearing to avoid charge sloshing and ensure smooth convergence.

Note: "set fermi_temp" is deprecated. See "set smearing" and "set smearing_width".

<pre>Syntax:
set fermi_temp [smearing width in Kelvin]</pre>

<pre>Example:
set fermi_temp 300</pre>

</td></tr>

<tr>
<td>set smearing </td>
<td>The smearing variable defines the occupation of states using either a Gaussian or Fermi-Dirac distribution. Metallic systems require empty states and smearing to avoid charge sloshing and ensure smooth convergence.

Valid options are:</p>
<ul>
<li>Gaussian/GAUSSIAN/gaussian</li>
<li>Fermi/FERMI/fermi</li>
</ul>

<pre>Syntax:
set smearing [option]</pre>

<pre>Example:
set smearing GAUSSIAN</pre>

</td></tr>


<tr>
<td>set smearing_width </td>
<td>

The smearing_width variable specifies the degree of smearing. Partial occupancies are determined according to either a Fermi or Gaussian distribution, as specified by the smearing variable. It must be followed by the units in dimensions of energy (you can use "kelvin" for degrees kelvin times the Boltzmann constant).
<pre>Syntax:
set smearing_width [smearing width] [units]</pre>

<pre>Example:
set smearing_width 0.01 rydberg</pre>

</td></tr>




<tr>
<td colspan="1">randomize_wf</td>
<td colspan="1">The randomize_wf command is used to provide a reasonable starting value for electronic convergence.&nbsp; It should be called before the run command any time one isn't loading a saved wavefunction from a previous run.&nbsp; The default amplitude of 0.02 is usually sufficient.

<pre>Syntax:
randomize_wf [(optional) amplitude]</pre>

<pre>Example:
randomize_wf</pre>

</td></tr>


<tr>
<td>run</td>
<td>
<p>The run command executes the simulation loop.&nbsp; The first argument sets the number of ionic iterations (e.g. MD steps) that are run:&nbsp; when converging the initial wavefunction this should be set to 1 or 0.&nbsp; The second argument sets the number of self-consistent iterations.&nbsp; For systems without empty states, only self-consistent iterations should be used.&nbsp; The third argument sets the number of non-self-consistent iterations to be run each self-consistent iteration:&nbsp; for systems with empty states, this should be set greater than one, typically 2-5.&nbsp; This triggers the use of charge mixing and is needed for efficient convergence.</p>
<p>Special case:&nbsp; for some systems, a better starting point can be obtained by first initializing the system with a (fixed) localized density and minimizing the wavefunction by running several non-self-consistent iterations using the -atomic_density flag, e.g.

<pre>
run -atomic_density 0 1 30</pre>

<p>The normal run command should then immediately follow.</p>

<pre>Syntax:
run [nionic] [nscf] [(optional)nite]</pre>

<pre>Example:
run 100 1</pre>

</td></tr>


<tr>
<td colspan="1">save</td>
<td colspan="1">
<p>The save command is used to checkpoint the simulation, storing the orbitals in binary, xml, CASINO, or one of several visualization formats.&nbsp; The format flag can be:</p>
<ul>
<li>save -states dir/name:&nbsp; saves one binary file per electronic orbital, can be loaded from any parallel distribution.&nbsp; The directory dir must exist before the command is called.</li>
<li>save -dump dir/name:&nbsp; saves one binary file per MPI task.&nbsp; Faster, but can only be loaded on the same number of MPI tasks and nrowmax.</li>
<li>save -fast dir/name:&nbsp; saves one binary file per N MPI tasks, where N is set to take advantage of specific hardware architecture.&nbsp; For BG/Q, for example, only one file per I/O node is written to avoid contention.&nbsp; Can only be loaded on the same number of tasks and nrowmax.</li>
<li>save -xml file.xml:&nbsp; saves a complete system checkpoint in XML format, using the <a href="http://www.quantum-simulation.org/">schema defined by the Gygi group</a>.&nbsp;&nbsp;</li>
<li>save -vmd dir/name:&nbsp; saves all the orbitals for visualization in VMD CUBE format.</li>
<li>save -casino dir/name:&nbsp; saves a trial wavefunction for use in CASINO DMC calculations.</li></ul>
<p>Additional details on checkpointing can be found on <ac:link><ri:page ri:content-title="Checkpointing:  file formats and strategies" /><ac:plain-text-link-body><![CDATA[the checkpointing details and strategies page]]></ac:plain-text-link-body></ac:link>.</p>

<pre>Syntax:
save [format flag] [filebase]</pre>

<pre>Example:
save -states restart/gs</pre>

</td></tr>


<tr>
<td colspan="1">quit</td>
<td colspan="1">The quit command exits the code.

<pre>Syntax:
quit</pre>

</td></tr>
</tbody>
</table>
<p>&nbsp;</p>

<h2>Additional Options</h2>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<th>Command</th>
<th>Description</th></tr>

<tr>
<td>set threshold_scf<span class="confluence-link">&nbsp;</span></td>
<td>The threshold_scf variable stops the simulation once the total energy changes by less than the threshold amount over the chosen number of scf steps.&nbsp; Typical values for wavefunction convergence are 1.0E-9 or 1.0E-10 and 10-20 scf steps.&nbsp; For MD, larger thresholds can be used, e.g. 1.0E-5 and 3-4 scf steps.

<pre>Syntax:
set threshold_scf [energy threshold] [# of scf steps]</pre>

<pre>Example:
set threshold_scf 1e-5 4</pre>

</td></tr>


<tr>
<td colspan="1">set stress</td>
<td colspan="1">Setting the stress variable to "ON" enables cell dynamics and prints the stress tensor to the output file. The default value is "OFF".

<pre>Syntax:
set stress [option]</pre>

<pre>Example:
set stress ON</pre>

</td></tr>


<tr>
<td colspan="1">set iprint</td>
<td colspan="1">The iprint variable controls how often the occupation and eigenvalues are printed to output when empty states are used.&nbsp; The default value is 1, i.e. printing occupation and eigenvalues after every scf iteration.

<pre>Syntax:
set iprint [# of scf steps]</pre>

<pre>Example:
set iprint 10</pre>

</td></tr>


<tr>
<td>set run_timer</td>
<td>The run_timer variable sets a time limit on all subsequent run commands.&nbsp; Within a run command, if the code estimates that the current number of iterations will exceed the time limit, the number of iterations will be reduced to finish within the limit and no further run commands will be executed.&nbsp; Only one save command and one savesys command will be executed once the run_timer is exceeded, all subsequent save commands will be skipped.
Options for units of time include:</p>
<ul>
<li>days:&nbsp;expressed as "d", "D", "day", "days", "Days"</li>
<li>hours:&nbsp;expressed as "h", "H", "hour", "hours", "Hours"</li>
<li>minutes:&nbsp;expressed as "m", "min", "Min", "mins", "minute", "minutes", "Minutes"</li>
<li>seconds:&nbsp;This is the default. Units will be interpreted as seconds if none of the above options are provided </li>
</ul>

<pre>Syntax:
set run_timer [time] [unit]</pre>

<pre>Example:
set run_timer 11 H
set run_timer 0.5 days
set run_timer 100 Min </pre>

</td></tr>


<tr>
<td>set wf_diag</td>
<td>
<p>The wf_diag variable can be used to force subspace diagonalization of the orbitals in cases where they otherwise would not be (nempty = 0), or to enable computation of Maximally-Localized Wannier Functions.&nbsp; Valid options are:</p>
<ul>
<li>T:&nbsp; subspace diagonalization is on, the orbitals are replaced by eigenfunctions, the eigenvalues are computed and printed.</li>
<li>F:&nbsp; subspace diagonalization is off.</li>
<li>EIGVAL:&nbsp; subspace diagonalization is on, only eigenvalues are computed and printed.</li>
<li>MLWF:&nbsp; Maximally-Localized Wannier Functions are computed.</li>
<li>MLWFC:&nbsp; Only the centers of the maximally-localized Wannier functions are computed and printed.</li></ul>
Note: Using PSDA for wavefunction dynamics will not work when wf_diag is true.

<pre>Syntax:
set wf_diag [option]</pre>

<pre>Example:
set wf_diag T</pre>

</td></tr>


<tr>
<td>set ecutprec</td>
<td>Defines the energy cutoff used by the preconditioner.&nbsp; Qball uses a simple diagonal preconditioning matrix, where the diagonal terms are equal to the inverse kinetic energy of the corresponding plane wave.&nbsp; To avoid instability, it is often best to instead use a constant value for the lowest energy terms.&nbsp; The ecutprec variable defines the boundary below which preconditioning terms are replaced by a constant.&nbsp; Typical values are in the range of 4-8 Ry.

<pre>Syntax:
set ecutprec [value (Ry)]</pre>

<pre>Example:
set ecutprec 8</pre>

</td></tr>


<tr>
<td colspan="1">set charge_mixing</td>
<td colspan="1">
<p>The charge_mixing variable can be used to change mixing algorithms or disable mixing entirely.&nbsp; Options include:</p>
<ul>
<li>ANDERSON:&nbsp; Anderson accelerated charge mixing (default).</li>
<li>SIMPLE:&nbsp; simple charge mixing.</li>
<li>OFF:&nbsp; no charge mixing.</li></ul>
<p>The default charge mixing parameters (below) are set to be relatively aggressive, and should be modified for systems which are converging slowly or not at all.&nbsp; Some systems (e.g. surfaces, transition metals) can be highly sensitive to mixing parameters and require very conservative options to converge at all.</p>

<pre>Syntax:
set charge_mixing [option]</pre>

<pre>Example:
set charge_mixing ANDERSON</pre>

</td></tr>


<tr>
<td>set charge_mix_coeff</td>
<td>Sets the mixing coefficient.&nbsp; Values should be between 0.0 and 1.0.&nbsp; The most conservative value is 1.0, the default value is 0.5.

<pre>Syntax:
set charge_mix_coeff [value]</pre>

<pre>Example:
set charge_mix_coeff 0.7</pre>

</td></tr>


<tr>
<td colspan="1">set charge_mix_rcut</td>
<td colspan="1">Sets the mixing cutoff.&nbsp; The default value is 10 a.u., smaller values are more conservative.

<pre>Syntax:
set charge_mix_rcut [value (a.u.)]</pre>

<pre>Example:
set charge_mix_rcut 7</pre>

</td></tr>


<tr>
<td>set charge_mix_ndim </td>
<td>Sets the dimension of the Anderson acceleration of charge mixing, i.e. the number of past density snapshots that are included in the mixed density.&nbsp; The default value is 3.

<pre>Syntax:
set charge_mix_ndim [value]</pre>

<pre>Example:
set charge_mix_ndim 2</pre>


</td></tr>


<tr>
<td>kpoint</td>
<td>The kpoint command defines all the k-points to be sampled over along with their associated weights.&nbsp; The default usage is to provide k-points in crystalline coordinates, e.g. fractions of reciprocal lattice vectors.&nbsp; However, if desired, one can provide k-points in Cartesian coordinates by adding the keyword &quot;cartesian&quot; after the weight.&nbsp; The user is expected to provide a sensible set of k-points:&nbsp; the code will not prevent you from running something mathematically incorrect or physically illogical.


<pre>Syntax:
kpoint [kx] [ky] [kz] [weight] [coordinate system (optional)]</pre>

<pre>Example:
kpoint 0.0 0.0 0.0 1.0</pre>

</td></tr>


<tr>
<td colspan="1">symmetry</td>
<td colspan="1">The symmetry command defines the symmetry operators to apply to the charge density to correctly sample the full Brillouin zone from an irreducible set of k-point vectors.


<pre>Syntax:
symmetry [s00 s01 s02 s10 s11 s12 s20 s21 s22]</pre>

<pre>Example:
symmetry 1 0 0 0 1 0 0 0 1 </pre>

</td></tr>


<tr>
<td colspan="1">set nparallelkpts</td>
<td colspan="1">Sets the number of k-points to be done in parallel during the run.&nbsp; The number of MPI tasks should be divisible by nparallelkpts.&nbsp; If the number of tasks is a multiple of the total number of k-points, the best parallel efficiency will be achieved when nparallelkpts is equal to the number of k-points.&nbsp; Otherwise, one should choose a value that leaves a roughly equal number of k-points on each subset of tasks.&nbsp; For example, if one is running with 20 k-points on 64 tasks, setting nparallelkpts to 4 will result in five k-points on each group of 16 tasks.&nbsp; If nparallelkpts were set to 16 in this example, one would end up with 12 groups of four tasks which had only one k-point and four groups and four tasks which had two, resulting in significant load imbalance.


<pre>Syntax:
set nparallelkpts [value]</pre>

<pre>Example:
set nparallelkpts 2</pre>

</td></tr>


<tr>
<td colspan="1">set ecutden</td>
<td colspan="1">Sets the cutoff of the charge density basis independently of the plane wave basis used for the orbitals.&nbsp; By default, the charge density basis cutoff is 4*ecut, but with ultrasoft pseudopotentials it may be necessary to increase the charge density cutoff beyond that to achieve convergence.


<pre>Syntax:
set ecutden [value (Ry)]</pre>

<pre>Example:
set ecutden 30 </pre>

</td></tr>


<tr>
<td colspan="1">set memory</td>
<td colspan="1">&nbsp;

Valid options are:</p>
<ul>
<li>HUGE/huge</li>
<li>LARGE/large</li>
<li>NORMAL/normal</li>
<li>COMPACT/compact</li>
</ul>

<pre>Syntax:
set memory [option]</pre>

<pre>Example:
set memory HUGE</pre>

</td></tr>


<tr>
<td colspan="1">set hubbard_u</td>
<td colspan="1">&nbsp;

Note that the U parameter is set in Hartrees!

<pre>Syntax:
set hubbard_u [species] [U (Ha)] [orbital l local]</pre>

</td></tr>


<tr>
<td colspan="1">set savewffreq</td>
<td colspan="1">&nbsp;

<pre>Syntax:
set savewffreq [# of steps] [filebase] [orbital # (optional)]</pre>

<pre>Example:
set savewffreq 100 restart/gs</pre>

</td></tr>


<tr>
<td colspan="1">set savedenfreq</td>
<td colspan="1">&nbsp;

<pre>Syntax:
set savedenfreq [# of steps] [filebase (optional)]</pre>

<pre>Example:
set savedenfreq 100 restart/gs</pre>

</td></tr>


<tr>
<td colspan="1">&nbsp;</td>
<td colspan="1">&nbsp;</td></tr>


<tr>
<td colspan="1">&nbsp;</td>
<td colspan="1">&nbsp;</td></tr>


<tr>
<td>![shell command]</td>
<td>
<p>Execute a shell command, e.g.</p>

<pre>Example:
!cp md1.sys latest.sys</pre>
</td></tr>


<tr>
<td>[input filename]</td>
<td>Open file and execute commands within.&nbsp; All cell, species and atom commands are typically stored within a separate .sys file.&nbsp; K-point and symmetry commands are often stored in a separate file as well.&nbsp; This feature can also be used to store checkpoint commands between runs, and updated from the batch script or using the shell command.
</td></tr>
</tbody>
</table>


<h2>Moving the Atoms:&nbsp; Structural Relaxation and Molecular Dynamics</h2>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<th>Command</th>
<th>Description</th></tr>


<tr>
<td>set dt</td>
<td>The ionic time step in atomic units.&nbsp; (1 a.u. = 0.0241888 femptoseconds)


<pre>Syntax:
set dt [ionic time step (a.u.)]</pre>

<pre>Example:
set dt 0.02</pre>

</td></tr>


<tr>
<td>set atoms_dyn</td>
<td>
<p>The atoms_dyn variable defines the method used to move the atoms.&nbsp; Options include:</p>
<ul>
<li>LOCKED:&nbsp; do not allow the atoms to move (default)</li>
<li>MD:&nbsp; molecular dynamics</li>
<li>SD:&nbsp; steepest descent</li>
<li>SDA:&nbsp; steepest descent with Anderson acceleration</li>
<li>CG:&nbsp; conjugate gradient</li>
<li>BMD:&nbsp; blocked molecular dynamics</li>
<li>IMPULSIVE:&nbsp; velocities are kept fixed</li></ul>
<p>See the page on structural relaxation (to be added) for further information on when and how to use the different algorithms.</p>


<pre>Syntax:
set atoms_dyn [option]</pre>

<pre>Example:
set atoms_dyn MD</pre>

</td></tr>



<tr>
<td>set cell_dyn</td>
<td>
<p>The cell_dyn variable defines the method used to change the shape and volume of the cell.&nbsp; Options include:</p>
<ul>
<li>LOCKED:&nbsp; do not allow the cell to change shape or volume (default)</li>
<li>SD:&nbsp; relax via steepest descent</li>
</ul>
<p>Note that the variable "stress" must be set to "ON" to allow the cell shape and/or volume to change.</p>
<pre>Syntax:
set cell_dyn [option]</pre>

<pre>Example:
set cell_dyn SD</pre>

</td></tr>


<tr>
<td>set cell_lock</td>
<td>
<p>The cell_lock variable defines which characteristics of the cell will remain fixed during cell dynamics. The default setting is "OFF". &nbsp; Options include:</p>
<ul>
<li>A:&nbsp; Lock the 'A' lattice vector.</li>
<li>B:&nbsp; Lock the 'B' lattice vector.</li>
<li>C:&nbsp; Lock the 'C' lattice vector.</li>
<li>R:&nbsp; Lock the aspect ratio.</li>
<li>S:&nbsp; Lock the shape of the cell.</li>
<li>V:&nbsp; Lock the volume of the cell.</li>
</ul>

<p>Multiple options may be chosen by concatenating two or more of the above characters, as done in the first example.</p>

<pre>Syntax:
set cell_lock [options]</pre>

<pre>Example 1:
set cell_lock ACV</pre>

<pre>Example 2:
set cell_lock S</pre>

</td></tr>



<tr>
<td>
<p>set threshold_force<span class="confluence-link">&nbsp;</span></p></td>
<td>The threshold_force variable stops the simulation once the magnitude of the maximum force component on any atom remains less than the threshold amount over the chosen number of ionic steps.

<pre>Syntax:
set threshold_force [force threshold]</pre>

<pre>Example:
set threshold_force 0.0001 10 </pre>

</td></tr>


<tr>
<td>set thermostat</td>
<td>
<p>The thermostat variable chooses the thermostat method.&nbsp; Options include:</p>
<ul>
<li>OFF:&nbsp; thermostat is disabled (default).</li>
<li>SCALING:&nbsp; simple velocity rescaling</li>
<li>ANDERSEN: stochastic thermostat, particle velocities are changed randomly with frequency 1/th_time with velocities sampled from a Maxwell distribution.</li>
<li>LOWE: stochastic thermostat, similar to Andersen but with total momentum conservation.</li></ul>


<pre>Syntax:
set thermostat [option]</pre>

<pre>Example:
set thermostat ANDERSEN</pre>

</td></tr>


<tr>
<td>&nbsp;set th_temp</td>
<td>The th_temp variables sets the target thermostat temperature in Kelvin.&nbsp; The default value is 0 K.


<pre>Syntax:
set th_temp [thermostat temperature (K)]</pre>

<pre>Example:
set th_temp 1000</pre>

</td>
</tr>


<tr>
<td colspan="1">&nbsp;set th_time</td>
<td colspan="1">The th_time variable sets the thermostat time constant.&nbsp; For the scaling thermostat, this corresponds to how quickly velocities are rescaled toward the target temperature.&nbsp; For stochastic thermostats, this controls the collision frequency.&nbsp; The default value is 5000.0 a.u.

<pre>Syntax:
set th_time [thermostat time scale (a.u.)]</pre>

<pre>Example:
set th_time 1000.0</pre>

</td></tr>


<tr>
<td>&nbsp;set th_width</td>
<td>The th_width variable sets the thermostat temperature window size for the scaling thermostat.&nbsp; Smaller values keep the temperature more tightly coupled to the reference temperature defined by th_temp, but can unphysically damp thermal fluctuations.&nbsp; Larger values may allow the temperature to stray undesirably far from the reference temperature.&nbsp; The default value is 100 K.

<pre>Syntax:
set th_width [thermostat width (K)]</pre>

<pre>Example:
set th_width 300</pre>


</td></tr>


<tr>
<td>&nbsp;set center_of_mass</td>
<td>
<p>&nbsp;Set desired behavior of the total system center of mass.&nbsp; Options include:</p>
<ul>
<li>FREE:&nbsp; System center of mass is allowed to move (default).</li>
<li>FIXED:&nbsp; Particle velocities are shifted every ionic step to keep the center of mass position fixed.</li></ul>

<pre>Syntax:
set center_of_mass [option]</pre>

<pre>Example:
set center_of_mass FIXED</pre>

</td></tr>


<tr>
<td>&nbsp;set wf_extrapolation</td>
<td>Sets algorithm used to choose starting guess for wavefunction at the beginning of each ionic iteration, using the previous ionic positions and wavefunction.&nbsp; Options include:
<ul>
<li>SIMPLE:&nbsp; linear extrapolation using stored wavefunction velocity.</li>
<li>ASP:&nbsp;</li>
<li>NTC:&nbsp;</li></ul>

<pre>Syntax:
set wf_extrapolation [option]</pre>

<pre>Example:
set wf_extrapolation simple</pre>

</td></tr>


<tr>
<td>lock</td>
<td>The lock command prevents any atom of the given species name or atom name from changing position during the simulation.


<pre>Syntax:
lock [atom name or species name]</pre>

<pre>Example:
lock H1</pre>

</td></tr>


<tr>
<td colspan="1">savesys [.sys filename]</td>
<td colspan="1">Save atomic positions, species and cell information in a .sys file for future restarting.&nbsp; Use in conjunction with the save command to checkpoint systems where the atoms have moved from their original positions.

<pre>Syntax:
savesys [.sys filename]</pre>

<pre>Example:
savesys testMD</pre>

</td></tr>


<tr>
<td colspan="1">mdsave</td>
<td colspan="1">Save a snapshot of the current ionic iteration (electronic orbitals, .sys file, and md iteration number) in a md.000[iteration #] subdirectory.

<pre>Syntax:
mdsave </pre>

</td></tr>


<tr>
<td colspan="1">set mditer</td>
<td colspan="1">Use the mditer variable to manually override the iteration # stored by a past save command.&nbsp; By default, the code will automatically save and load the iteration number whenever the wavefunction is saved or loaded.

<pre>Syntax:
mditer [ionic iteration #]</pre>

<pre>Example:
mditer 10</pre>

</td></tr>


<tr>
<td colspan="1">set savefreq</td>
<td colspan="1">Set this variable to automatically execute the mdsave command every savefreq ionic steps.&nbsp; This option is off by default.

<pre>Syntax:
set savefreq [# of ionic steps]</pre>

<pre>Example:
set savefreq 20</pre>

</td></tr>


<tr>
<td colspan="1">set_velocity</td>
<td colspan="1">Sets the velocity of the selected atom to the specified velocity.

<pre>Syntax:
set_velocity [atom name] [vx] [vy] [vz]</pre>

<pre>Example:
set_velocity H1 .02 .02 .02</pre>

</td></tr>
</tbody>
</table>
<p>&nbsp;</p>

<h2>TDDFT and Ehrenfest Dynamics:&nbsp; Evolving the Electrons Explicitly in Time</h2>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<th>Command</th>
<th>Description</th></tr>


<tr>
<td>set TD_dt&nbsp;</td>
<td>The electronic time step in atomic units.&nbsp; For Ehrenfest dynamics, where both electrons and atoms evolve in time simultaneously, define both the TD_dt and dt variables.

<pre>Syntax:
set TD_dt [electronic time step (a.u.)]</pre>

<pre>Example:
set TD_dt 0.01</pre>

</td></tr>


<tr>
<td>set force_complex_wf</td>
<td>When set to "ON", this variable forces the wave-functions to be complex, even in cases that only require real wave-functions. This is necessary for TDDFT runs.

<pre>Syntax:
set force_complex_wf [option]</pre>

<pre>Example:
set force_complex_wf ON</pre>

</td></tr>

<tr>
<td>set vector_potential_dynamics</td>
<td>Selects the dynamics of the uniform vector potential. The options are "none", where no dynamics is used, and "polarization", where the polarization of the cell is taken into account following the approach of <a href="https://doi.org/10.1103/PhysRevB.62.7998">Bertsch et al. [Phys. Rev. B 62 7998 (2000)].</a>

<pre>Syntax:
set vector_potential_dynamics [option]</pre>

<pre>Example:
set vector_potential_dynamics polarization</pre>

</td></tr>

</tbody></table>

<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>