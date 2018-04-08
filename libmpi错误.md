# 错误:undefined reference to symbol '_ZN3MPI8Datatype4FreeEv'     usr/lib/libmpi_cxx.so.1: error adding symbols: DSO missing from command line
   > undefined reference to symbol '_ZN3MPI8Datatype4FreeEv'
>     usr/lib/libmpi_cxx.so.1: error adding symbols: DSO missing from command line

## 原因:
是系统的动态链接库管理ld因升级有了变化，主要表现为依赖的包再次依赖不会自动展开，报一个很烦人的错误

## 解决办法:

编译的时候加上mpi链接就行,CMakeLists.txt里面加上
> SET(CMAKE_C_COMPILER mpicc)

> SET(CMAKE_CXX_COMPILER mpicxx)

> include_directories(MPI_INCLUDE_PATH)

> target_link_libraries(mytest ${MPI_LIBRARIES})
> 

[https://www.jianshu.com/p/bef30ce2b1de](https://www.jianshu.com/p/bef30ce2b1de)