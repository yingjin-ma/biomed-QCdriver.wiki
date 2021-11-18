# Welcome to the biomed-QCdriver wiki!

## OpenMolcas Parallel Test 

###  8.4-v21.06-intel + intelMKL

* compiler/intel/2019.4.243
* mpi/intelmpi/2021.1.1 
* GA/5.6_Intel-2019_IntelMPI-2021.1.1 
* HDF5/1.12.1-CMake 
* OpenSSL/1.1.1 
* CMake/3.21.2 
* Python/3.9.7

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
2nx2c (16ND,4/32) |6|17|80|6|39|167|35
  
            
###  8.4-v21.06 GNU + OpenBLAS

OpenBLAS
make USE_OPENMP=1 NO_LAPACK=0 INTERFACE64=1
make PREFIX=/public/home/mayj/Quantum_Soft/OpenBLAS-git/v2 install

FC=mpif90 CC=mpicc CXX=mpic++ ccmake ../

8.4-v21.06-GNU-OpenBLAS | gateway | seward | rasscf | expbas | seward | rasscf | caspt2 
---|---|---|---|---|---|---|---|
32              |3|30|133|3|180|394|3225
32AG            |3|29|135|3|180|300|3213
64              |4|28|119|6|112|267|3209
4n x 8c (2ND)   |3|37|252|5|134|599|1123
4n x 8c (2ND,AG)|4|37|253|5|142|605|1124
4n x 4c (4ND)   |7|35|149|9|123|347|1614
128             |4|35|118|7|167|299|3284 
