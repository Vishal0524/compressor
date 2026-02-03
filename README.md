A custom Run-Length Encoding (RLE) variant combined with a Dictionary-Based Compression algorithm (similar to LZW or LZ77).While standard JPEG files use Huffman coding and Discrete Cosine Transform (DCT), the specific logic you've outlined—separating "unique" vs. "regular" blocks and using a bit-flag (0 or 1) to toggle between them—is a classic approach to lossless data compression.


data block
```
fffdbe09 080e4100 20202020 20202020
20202020 00000000 00000000 080e4100
464e457f 00010101 20202020 20202020
```

It is a .jpg file where sequence of hex values corresponds to specific instruction and datapoints for every pixel, color and compression detail within the image file.

Digital encoding : digital info like img is stored in binary data.hexadecimal numbers in image are a more compact, human readable way to represent the binary bytes.

2 lists : same size

regular/block list
idx  |  block
000     080e4100
001     20202020
002     00000000


unique list
idx  |  block
000     fffdbe09
001     464e457f
002     00010101

divide the data block/file into 32bit blocks -> 4 byte int.
parse into the blocks one by one.

step -1 :if a block is not repeated any where else then it is listed under the block of the unique list with idx - 12bit with additional 0 for retrieval from the unique list.

step -2 :
    if a block is repeated any where else then it is listed under the block of the regular/block list with idx - 12bit with additional 1 for retrieval from the unique list. for every same block assign the 12bit with 1 as 1000. 

    if a block is regular and repeated in sequence/row/conservative then idx - 12 bit that is 001 then additional n is added like 3001 if there are 3 times of block in same row.

    if we come across those same sequence block existed already in the blocklist then use the same idx -12bit 001 and check for consecutiveness/repeated if repeated then do 2001.



