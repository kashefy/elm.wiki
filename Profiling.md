Profiling your code and finding out where all the time is going.

Build the ELM Libraries for profiling:
`cmake <other config paramters> -DCMAKE_BUILD_TYPE=Profile ~/src/elm`

Running any executable from this profile build generates a gmon.out file in your current directory.

Generate a tab separated text file in which the timing info is parsed.

`gprof \<executable\> ./gmon.out > x.txt`