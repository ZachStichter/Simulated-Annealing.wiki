Scripts & databases that should help jump start any project.

* ZDock database: the UMass Med school ZDock protein docking benchmark database
* HPCC Information: linux code & information unique to the WKU HPCC
* Scripts: helpful AMBER scripts. It's always best to adapt a wheel, rather than reinvent one


#  ZDock Database
[[External] UMass Med ZDock Database](https://zlab.umassmed.edu/benchmark/)

# HPCC Information
The following commands may be helpful:<br>
`qstat`: Brings up the list of active jobs you have submitted. (Useful for making sure a submission script has properly initialized, or for verifying status when returning to a project)<br>
`vi [filename]`: Opens a file in the vi command line text editor. (You will likely make any necessary changes using vi)<br>
`qsub [filename]`: Submit an submit script (.sh) for processing on the cluster

# Scripts
## Input Scripts
### 01_heat.in
&cntrl<br> &nbsp; imin = 0,<br>&nbsp; irest = 0,<br>&nbsp; ntx = 1,<br>&nbsp; ntb = 1,<br>&nbsp; cut = 10.0,<br>&nbsp; ntr = 1,<br>&nbsp; ntc = 2,<br>&nbsp; ntf = 2,<br>&nbsp; tempi = 0.0,<br>&nbsp; temp0 = 300.0,<br>&nbsp; ntt = 3,<br>&nbsp; gamma_ln = 1.0,<br>&nbsp; nstlim = 10000, dt = 0.002 <br>&nbsp; ntpr = 100, ntwx = 100, ntwr = 1000 <br>&nbsp;/<br> Keep DNA fixed with weak restraints<br> 10.0<br> RES 1 20<br> END<br> END

_Remember to change residue numbers_

### 01_min.in
polyA-polyT 10-mer: initial minimization solvent + ions<br>
 &cntrl<br>
  &nbsp;imin   = 1,<br>
  &nbsp;maxcyc = 2000,<br>
  &nbsp;ncyc   = 1000,<br>
  &nbsp;ntb    = 1,<br>
  &nbsp;ntr    = 1,<br>
  &nbsp;cut    = 10.0<br>
 /<br>
Hold the DNA fixed<br>
500.0<br>
RES 1 20<br>
END<br>
END<br>

_Remember to change residue numbers_

### 01_prod.in
 &cntrl<br>
  &nbsp;imin = 0, irest = 1, ntx = 7,<br>
  &nbsp;ntb = 2, pres0 = 1.0, ntp = 1,<br>
  &nbsp;taup = 2.0,<br>
  &nbsp;cut = 10.0, ntr = 0,<br>
  &nbsp;ntc = 2, ntf = 2,<br>
  &nbsp;tempi = 300.0, temp0 = 300.0,<br>
  &nbsp;ntt = 3, gamma_ln = 1.0,<br>
  &nbsp;nstlim = 50000, dt = 0.002,<br>
  &nbsp;ntpr = 100, ntwx = 100, ntwr = 1000<br>
 /

### 02_min.in
&cntrl<br>
&nbsp;  imin   = 1,<br>
&nbsp;  maxcyc = 5000,<br>
&nbsp;  ncyc   = 2000,<br>
&nbsp;  ntb    = 1,<br>
&nbsp;  ntr    = 0,<br>
&nbsp;  cut    = 10.0<br>
 /

## Submit Scripts
### Fixed Protein
&#35;!/bin/bash <br>
&nbsp;  2 #PBS -l procs=100<br>
&nbsp;  3 #PBS -o mpiAmber.out<br>
&nbsp;  4 #PBS -e mpiAmber.error<br>
&nbsp;  5 <br>
&nbsp;  6 cd $PBS_O_HOME/Fab2<br>
&nbsp;  7 mpirun sander -O -i 01_Min.in -o min1.out -p 1ay1.prmtop -c 1ay1.inpcrd -r min1.rst<br>
### Free Protein
&#35;!/bin/bash<br>
&nbsp;  2 #PBS -l procs=100<br>
&nbsp;  3 #PBS -o mpiAmber.out<br>
&nbsp;  4 #PBS -e mpiAmber.error<br>
&nbsp;  5 <br>
&nbsp;  6 cd $PBS_O_HOME/Fab2<br>
&nbsp;  7 mpirun sander -O -i 02_Min.in -o min2.out -p 1ay1.prmtop -c min1.rst -r min2.rst<br>
### Protein Heating
&#35;!/bin/bash
&nbsp;  2 #PBS -l procs=100<br>
&nbsp;  3 #PBS -o mpiAmber.out<br>
&nbsp;  4 #PBS -e mpiAmber.error<br>
&nbsp;  5 <br>
&nbsp;  6 cd $PBS_O_HOME/Fab2<br>
&nbsp;  7 mpirun sander -O -i 01_Heat.in -o heat1.out -p 1ay1.prmtop -c min2.rst -r heat1.rst -x 01_Heat.mdcrd -ref     min2.rst<br>