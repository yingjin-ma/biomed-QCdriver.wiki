# Welcome to the biomed-QCdriver wiki!

## OpenMolcas Parallel Test 

module load apps/anaconda3/2019.10
module load apps/openmolcas/24Jan20/hpcx-2.4.1-gcc-7.3.1
export MOLCAS=/public/software/apps/openmolcas/24Apr20/hpcx-2.4.1-intel-2017.5.149

C Compiler ID: GNU
C flags: -std=gnu99
Fortran Compiler ID: GNU
Fortran flags: -fno-aggressive-loop-optimizations -cpp -fdefault-integer-8
Definitions: _MOLCAS_;_I8_;_LINUX_;_GA_;_MOLCAS_MPP_;_OPENBLAS_
Parallel: ON (GA=ON)

8.4-v19.11-intel(GNU?) | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 (error)
---|---|---|---|---|---|---|---|
1                |1|27|1197|-|133|1951|1246
2                |1|28|618|1|135|1055|2164
4                |2|27|328|1|131|597|1583
8                |1|26|188|1|121|378|2017
16               |2|24|138|1|104|274|2997
32               |3|26|136|2|110|283|- 
64               |5|27|139|8|82|414|- 
64-OMP           |5|29|213|3|125|384|3221 
128              |6|33|133|8|108|275|- 
256              |5|49|151|10|188|291|- 
512              |6|79|168|7|483|304|- 
1024             |6|145|190|7|1061|-|- 

###  8.4-v.06-intel + GA + IntelMKL2021.1.1(active SCALAPACK)

* compiler/intel/2019.4.243
* mpi/intelmpi/2021.1.1 
* GA/5.6_Intel-2019_IntelMPI-2021.1.1 
* HDF5/1.12.1-CMake 
* OpenSSL/1.1.1 
* CMake/3.21.2 
* Python/3.9.7

C Compiler ID: Intel
C flags: -std=gnu99 -qopenmp
Fortran Compiler ID: Intel
Fortran flags: -fpp -i8 -r8 -heap-arrays -qopenmp
Definitions: _MOLCAS_;_I8_;_LINUX_;_MOLCAS_MPP_;_SCALAPACK_;_GA_
Parallel: ON (GA=ON)

8.4-v21.06-intel | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 (error)
---|---|---|---|---|---|---|---|
1                |3|31|1523|-|151|2465|1234 
1AG              |2|32|1530|-|153|2471|1243
2                |6|34|786|5|154|1317|-
2AG              |6|34|787|5|154|1317|-
4                |5|28|411|6|114|695|-
4AG              |5|28|410|6|125|692|79  
8                |5|24|229|6|71|419|82
8AG              |6|23|230|6|83|415|89
16               |10|28|166|13|68|324|90
16AG             |6|24|162|8|70|330|88
32               |10|30|152|12|125|319|81
32AG             |9|32|153|12|105|343|73
64    (2nodes)   |12|38|135|15|169|296|69
64S   (2nodes)   |27|39|139|15|160|300|66
4nx8c (2ND)      |6|16|169|6|63|312|49 
4nx8c (AG,2ND)   |7|16|174|6|73|321|51
4nx4c (4ND,16/32)  |7|14|81|6|36|170|34
4nx4c (4ND,16/32,AG) |6|14|81|6|37|165|34
128   (4nodes)   |18|59|137|23|244|315|65
128S  (4nodes)   |34|57|132|24|201|297|75
128S2 (4nodes)   |29|64|135|21|334|289|63
4b8c  (4ND)      |17|15|117|6|37|218|36
4b8c  (4ND,AG)   |6|17|109|6|39|225|35
2nx2c (16ND,4/32) |6|17|80|6|39|167|35

              
###  8.4-v21.06 GNU + GA + IntelMKL2021.1.1(active SCALAPACK)

C Compiler ID: GNU
C flags: -std=gnu99 -fopenmp
Fortran Compiler ID: GNU
Fortran flags: -fno-aggressive-loop-optimizations -cpp -fdefault-integer-8 -fopenmp
Definitions: _MOLCAS_;_I8_;_LINUX_;_MOLCAS_MPP_;_SCALAPACK_;_GA_
Parallel: ON (GA=ON)


8.4-v21.06-GNU-MKL | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 
---|---|---|---|---|---|---|---|
4n x 8c (4ND,numa)|5|74|2386|4|632|3735|474   
4n x 8c (4ND,numa,AG)|4|80|2875|6|751|4563|486  


###  8.4-v21.06 GNU + OpenBLAS

OpenBLAS
make USE_OPENMP=1 NO_LAPACK=0 INTERFACE64=1
make PREFIX=/public/home/mayj/Quantum_Soft/OpenBLAS-git/v2 install

FC=mpif90 CC=mpicc CXX=mpic++ ccmake ../

C Compiler ID: GNU
C flags: -std=gnu99 -fopenmp
Fortran Compiler ID: GNU
Fortran flags: -fno-aggressive-loop-optimizations -cpp -fdefault-integer-8 -fopenmp
Definitions: _MOLCAS_;_I8_;_LINUX_;_MOLCAS_MPP_;_GA_
Parallel: ON (GA=ON)

8.4-v21.06-GNU-OpenBLAS | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 
---|---|---|---|---|---|---|---|
32              |3|30|133|3|180|394|3225
4n x 8c (1ND,numa) |1|21|211|1|110|659|732
32AG            |3|29|135|3|180|300|3213
64              |4|28|119|6|112|267|3209
4n x 8c (2ND)   |3|37|252|5|134|599|1123
4n x 8c (2ND,AG)|4|37|253|5|142|605|1124
4n x 8c (2ND,numa) |3|22|126|4|103|457|687
2n x 8c (4ND)   |3|36|251|5|127|599|1141
2n x16c (4ND)   |6|48|314|9|150|653|1228
4n x 4c (4ND)   |7|35|149|9|123|347|1614
4n x 4c (4ND,AG)|3|32|143|5|124|338|1610
4n x 8c (4ND)   |5|39|153|5|136|470|1144
4n x 8c (4ND,numa)|3|24|83|6|106|574|672   
4n x 8c (4ND,numa,AG)|3|25|83|5|98|476|659   
8n x 4c (4ND)   |4|32|105|5|121|280|1556
8n x 2c (4ND)   |4|31|110|5|125|255|2688
128             |4|35|118|7|167|299|3284 

###  8.4-v21.06 GNU + OpenBLAS + ROCm

C Compiler ID: GNU
C flags: -std=gnu99
Fortran Compiler ID: GNU
Fortran flags: -fno-aggressive-loop-optimizations -fno-underscoring -cpp -fdefault-integer-8 -fmax-stack-var-size=1048576
Definitions: _MOLCAS_;_I8_;_LINUX_;_ROCM_BLAS_
Parallel: OFF (GA=ON)

8.4-v21.06-GNU-OpenBLAS | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 
---|---|---|---|---|---|---|---|
32              |3|21|1049|1|116|1865|-