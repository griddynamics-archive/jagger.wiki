# Known pitfalls

* All Jagger components like Master, Kernel, Agents should be started under java with **1.6.0_x** version.
* Jagger test could increase SuT load many times. Test configuration contains test that increase CPU load average to (26.66, 13.92, 6.46). Under that load SuT couldn't return
monitoring and profiling information correctly. That is why some monitoring and profiling plots could be missed in resulting report.