Welcome to the simontool wiki!

This program is licensed under the GPLv2.
(c) 2015-2017 Brian Degnan, and the Georgia Institute of Technology

Simontool is a program that is intended to aid in the development of hardware implementations of the Simon cipher.  The program creates Piece-Wise-Linear wave forms that are of an appropriate format for SPICE simulators. 

   Options for simontool:
    -a       output all PWL files
    -b <arg> configure the block size in bits
    -c <arg> limit clock cycles
    -d       decryption
    -e       encryption
    -k <arg> key size in bits
    -l <arg> include logfile with name
    -t <arg> text hex in ASCII
    -v <arg> set voltage for PWL data
    
An example of encryption for Simon 128/128: 
simontool -e -b 128 -k 128 -s 0f0e0d0c0b0a09080706050403020100 -t 63736564207372656c6c657661727420

An example of decryption for Simon 32/64 that creates strobe files and logs the iterative outputs to the file d.txt:
simontool.elf -d -b 32 -k 64 -s 4d837db932f2fa04  -t c69be9bb -l d.txt

Further documentation can be found in manual.txt