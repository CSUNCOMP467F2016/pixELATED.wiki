## PNGDecoder
* Overview  
PNGDecoder reads the raw bits of a png image and returns a canvas of the decoded image. It's not perfect.  

 * Usage:  

   ```javascript
   PNGDecoder( 'urltopng.png', function( PNGcanvas ) {  
         //PNGCanvas is a document canvas element   
      }  
   );
   ```  

* The PNG File Format
  (Bytes are all unsigned big-endian)
  This image format begins with a file signature followed by chunks.  
  * Signature:  
    * Detect Channel: 1 Byte  
      Non-ASCII to decrease chances of being interpreted as a text file and formatted in such a way to detect if a bit was cut off.
    * P: 1 Byte  
    * N: 1 Byte  
    * G: 1 Byte  
    * Carriage Return Character: 1 Byte  
    * Line Feed Character: 1 Byte  
    * DOS End Of File Character: 1 Byte  
    * Unix Line Feed Character: 1 Byte  

    The signature is always (as decimals):  
    `137 80 78 71 13 10 26 10`
  * Chunks:  
    PNGs main data structure is a chunk.  

    A chunk consists of:
    * Length: 4 Bytes  
      Length of the data section
    * Chunk Type: 4 Bytes
    * Data: Length Bytes
    * CRC: 4 Bytes  
      Cyclic Redundancy Code to check for corruption.  
    
    Chunk naming:  
      The chunk name indicates what is stored in its data.  
      Each letter in its name can be uppercase [U] or lowercase [l] to indicate more information about the chunk:  
    * First byte: [U] = critical, [l] = ancillary
      Critical chunks must be understood by both encoders and decoder while ancillary, or supportive, chunks need not be.  
    * Second byte: [U] = public, [l] = private
    * Third byte: currently unused
    Types of chunks:  
      
 
* Decoding
* Resources
    * [PNG Specification](https://www.w3.org/TR/PNG/)
    * [PNG Compression](http://www.zlib.org/feldspar.html) 


---