
# Introduction
The code was developed in Python to generate a potential file to be read by LAMMPS. LAMMPS reads EAM potentials in *funcfl* format. The EAM potential requires three sets of values- embedding energy, effective charge function and atomic electron density.

The *funcfl* format is summarized below   

    line 1 : comments. These are ignored
    line 2 : atomic number, mass, lattice constant, lattice type
    line 3 : Nrho,drho,Nr,dr,cutoff

where *Nrho* is the number of embedding energy values that are tabulated, *drho* is the spacing between atomic density values used to calculate embedding energy, *Nr* is the number of values of atomic electron density that are tabulated. *dr* is the spacing in distance which is used to calculate atomic electron density. After the header values, three arrays of embedding energy,effective charge function and atomic electron density are tabulated. 

## Effective Charge Density
