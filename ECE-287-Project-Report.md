# What Is DES?
Data Encryption Standard (DES) was created when the National Bureau of Standards called for new cryptographic algorithms to secure data involving crime, governmental purchases, healthcare records, and other high-value information. IBM developed an algorithm called LUCIFER, which was adopted and remodeled by the NBS to form the DES in 1977. Not long after, DES was adopted by other various domains outside off the government such as banking and non-digital media (public telephone lines). Today, the original DES algorithm is no longer used as it is relatively easy to break with modern computers. A very similar replacement is Triple DES which simply runs the algorithm three times with three different keys. However, this method is relatively slow compared to other algorithms and as such is not used much.

# How It Works.

**KEY GENERATION**

The way DES works is that it takes a 64 bit message and encrypts it using an apparent 64 bit key, who’s every 8th bit is ignored by the algorithm, making the actual key size only 56 bits. The next step is to generate 16 subkeys from the key. The key is rearranged according to Table 1. To explain, you rearrange the order by taking the 57th bit of the key, and it becomes the first, the 49th the 2nd, etc. resulting in a new 56-bit message.

Table 1

57   49    41   33    25    17    9

1   58    50   42    34    26   18

10    2    59   51    43    35   27

19   11     3   60    52    44   36

63   55    47   39    31    23   15

7   62    54   46    38    30   22

14    6    61   53    45    37   29

21   13     5   28    20    12    4
  
The 56-bit key is split half into two 28-bit blocks, C0 and Do. Blocks Cn and Dn¬ are computed using left shifts from the previous block. The number of shifts varies between numbers and is illustrated in Table 2.

Table 2

Iteration  Shift

Number     Number

1          1

2          1

3          2

4          2

5          2

6          2

7          2

8          2

9          1

10          2

11          2

12          2

13          2

14          2

15          2

16          1
 
Blocks Cn and Dn (1<n<16) are put back together to generate sixteen 56-bit keys, which are then rearranged (in the same manner as Table 1)to generate the 48-bit subkey, Kn, for each pair.

**ENCODING**

Now that the keys are generated, we can start on the actual encoding. The 64-bit input message is first rearranged (Table 4) into an initial permutation (IP).

Table 3

 14    17   11    24     1    5

 3     28   15     6    21   10

 23    19   12     4    26    8

 16     7   27    20    13    2

 41    52   31    37    47   55

 30    40   51    45    33   48

 44    49   39    56    34   53

 46    42   50    36    29   32

The IP is then divided into the left and right 32-bit block (L0 and R0 respectively). We then generate Ln and Rn (1<n<16) from the previous blocks, using the following equations, where + means XOR operation. 

Ln = Rn-1

Rn = Ln-1 + f(Rn-1, Kn)
 
To perform the f function, we first need to expand Rn-1 from 32 bits to 48 using the following Table 5.

Table 4

32     1    2     3     4    5

4     5    6     7     8    9

8     9   10    11    12   13

12    13   14    15    16   17

16    17   18    19    20   21

20    21   22    23    24   25

24    25   26    27    28   29

28    29   30    31    32    1
 
Using the resulting 48-bit expansion of Rn-1, we then XOR with Kn. We now look at this as eight groups of 6 bits, each operated on by the respective S box (Table 6), S-1 operates on the first 6 bits, S-2 on the second, etc. The first and last bits of the 6-bit block are read together, giving us a number between 0 and 3, and the middle four are read, giving us 0-15. Looking at the S boxes, the number 0-3 tells us what row to use, and the 0-15 tells us the column. We then obtain the specified number, and combine them back together sequentially for a message of 32 bits. The first of eight s-boxes are shown below.

Table 5   

14  4  13  1   2 15  11  8   3 10   6 12   5  9   0  7

0 15   7  4  14  2  13  1  10  6  12 11   9  5   3  8

4  1  14  8  13  6   2 11  15 12   9  7   3 10   5  0

15 12   8  2   4  9   1  7   5 11   3 14  10  0   6 13

This 32-bit message is run through a final permutation (Table 7) for the final result for the f function, and we then XOR this with Ln-1.
Table 6
 
At the end of the permutations of Ln and Rn, we put them back together, but with the right block on the left and the left block on the right. We then apply a final permutation to the 64-bit message (Table 8), which is the final encrypted data form.

Table 7
 
40     8   48    16    56   24    64   32
            
39     7   47    15    55   23    63   31
            
38     6   46    14    54   22    62   30
           
37     5   45    13    53   21    61   29
            
36     4   44    12    52   20    60   28
            
35     3   43    11    51   19    59   27
            
34     2   42    10    50   18    58   26
            
33     1   41     9    49   17    57   25

# Our Design
To get the algorithm started, a wrapper module is used which generates a known key and message. From here the two main modules are created which generate the key and the encrypted output. The wrapper module interacts with the encryption module and the encryption module takes the values from the key module.  

The key generation module was written as an FSM. It takes the 64-bit key input and runs it through the key generation process as described above. It takes the Key, rearranges it in the first permutation, splits the bits in half, and left shifts accordingly. The C and D blocks are put back together, and rearranged into the sub keys. Once all the keys are generated, the module gives an output signal and reverts back to the begin state.

The encryption module itself is where most of the work takes place. This involves a 10 step finite state machine which follows the steps outlined above. 6 of the 10 steps are looped a total of 16 times. This loop is what handles the iteration of the message with all of the different keys. A counter is used which increments every time the loop completes and this counter value is available as one of the display possibilities. After this counter completes, the final key is permutated one last time which is the final output of the encryption.

Some other notable support functions would be the ram and display modules. The ram modules are able to store values which is necessary in the complicated finite state machines used.  The display module outputs a given four bit value as a hex value to the 7-segment displays.  This allows the user to see what is currently stored in important registers by flipping a combination of the switches.  Switch0 is used as reset, switch1 toggles between the first and last 32 bits of the given ram, and switch2, switch3 allow for 4 different ram locations to be checked.  00 displays input number, 01 displays input key, 10 displays the encrypted output, and 11 displays the counter for the encryption state machine.  

# Results
Unfortunately the encrypted output was not exactly correct. There is an issue either with one of the many permutation blocks or the key module. The issue was narrowed out of the encryption block by checking every single ram register used over the entire module. There was not enough to do this for the key module and as such the issue was not solved.  However, the finite state machines themselves seem to be working well so a logical error must be occurring in the key module. This design could be improved by insuring the output is correct. It could also be improved by including some more functionality for user IO. It would be nice to be able to write in a key and a message instead of having it them as hard code in the Verilog script.

# Conclusion
Overall this project turned out to be much more difficult than originally anticipated. The majority of the struggle came with getting the finite state machines running correctly in the Verilog script. These state machines are much easier to write out on paper and give the false illusion that the program will be just as easy. However this project did prove to be very interesting and understanding the ideas behind encryption algorithms is very intriguing.

# Video Demonstration
The following video demonstrates some of the capabilities our design has.
https://youtu.be/3_nHP9_fWxQ

# Works Cited
Grabbe, J. “The DES Algorithm Illustrated.” The DES Algorithm Illustrated, page.math.tu-berlin.de/~kant/teaching/hess/krypto-ws2006/des.htm.

tutorialspoint.com. “Data Encryption Standard.” Www.tutorialspoint.com, Tutorials Point, 2018, www.tutorialspoint.com/cryptography/data_encryption_standard.htm.


