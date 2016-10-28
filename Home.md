
# Introduction
The code was developed in Python to generate a potential file to be read by LAMMPS. LAMMPS reads EAM potentials in *funcfl* format. The EAM potential requires three sets of values- embedding energy, effective charge function and atomic electron density.

The *funcfl* format is summarized below   

    line 1 : comments. These are ignored
    line 2 : atomic number, mass, lattice constant, lattice type
    line 3 : Nrho,drho,Nr,dr,cutoff

where *Nrho* is the number of embedding energy values that are tabulated, *drho* is the spacing between atomic density values used to calculate embedding energy, *Nr* is the number of values of atomic electron density that are tabulated. *dr* is the spacing in distance which is used to calculate atomic electron density. After the header values, three arrays of embedding energy,effective charge function and atomic electron density are tabulated. 

## Effective Charge Density

The effective charge density *Z(r)* is used to evaluate the pair potential part of equation. LAMMPS reads these values as,
<img src="http://www.sciweavers.org/tex2img.php?eq=r%20V%28r%29%20%3D%2027.2%20%5Ctimes%200.529%20%5Ctimes%20Z%5E2%28r%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="r V(r) = 27.2 \times 0.529 \times Z^2(r)" width="239" height="21" />

where *V(r)* is the pair potential term, *r* is the inter-atomic distance and <img src="http://www.sciweavers.org/tex2img.php?eq=%5Cepsilon_0&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="\epsilon_0" width="22" height="15" /> is vacuum permittivity.
The effective charge is described as,

<img src="http://www.sciweavers.org/tex2img.php?eq=Z%5E2%28r%29%20%3D%20a_1%28r_c%20-%20r%29%5E3%20%2B%20a_2%28r_c%20-%20r%29%5E4&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="Z^2(r) = a_1(r_c - r)^3 + a_2(r_c - r)^4" width="260" height="21" />


