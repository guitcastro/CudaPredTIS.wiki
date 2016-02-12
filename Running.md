### Input format

The following file format is expected to execute the algorithm:

Each line represent a non TIS mRNA sequence, the sequence must contain 40 RNA bases (a, c, g or t).  Beside the mRNA bases the line also contains three binary flags:

1. True if the sequence has an AUG in phase.
2. True if the sequence has a stop condon in the next 100 nucleotides in the downstream region.
2. True if the sequence has the condon GAG in phase in the next 100 nucleotides in the downstream region.

Each codon is coded in a binary sequence following the table bellow:

| codon | binary representation |
|:-:|:----:|
| A | 1000 |
| C | 0100 |
| G | 0010 |
| T | 0001 |

Each binary flag is represented by the following code sequence:

| Flag Value | binary representation |
|:-:|:----:|
| True | 0001 |
| False | 0010 |

Here is an exemple of one line of some input file:
0010010000100001100001000001010001000001100000011000100000010010010010001000100010000100100000100100000100010100000110000100000100101000000110000010000100010001000100010010