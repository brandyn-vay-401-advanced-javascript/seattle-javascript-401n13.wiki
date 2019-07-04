1. ## Better Understanding Of Buffer In Node.js
  * ### Binary data?
    * Binary is simply a set or a collection of 1's and 0's.
    * Each number in a binary, each 1 and 0 in a set are called a **Bit**.
    * Tom store or represent a piece of data, a computer needs to convert that data to its binary form
    * strong strings in binary
      * Your computer will first convert the string characters to a number then convert that number to its binary 
        form
  * ### Characters Sets
    * Defined rules of what exact number represents each character
  * ### Character Encoding
    * How the number should be represented in binaries
    * How many **bits** used to represent the number is **Character Encoding**
    * The definition of Character Encoding is the UTF-8
      * UTF-8 states that characters should be encoded in bytes
        * A byte is a set of 8 bits (eight 1's and 0's
          * For example 12 in binary is 1100 and when UTF-8 states that 12 should be in 8 bits
            * in UTF-8, the computer needs to add more bits to the left side of 12 so 12 will be actually stored 
              as 00001100
    * This is how computers store strings or characters in binaries
    * computers store all types of data in binaries
      * Also know as binary data
  * ### Stream
    * Stream in Node.js simply means a sequence of data being moved from one point to the other over time
      * The whole concept is, you have a huge amount of data to process, but you don’t need to wait for all the 
        data to be available before you start processing it
    * binary data being moved in the file system
      * For example moving the texts stored in file1.txt to file2.txt
  * ### Buffer
    * It is a small physical location in your computer, usually in the RAM, where data are temporally gathered, 
      wait, and are eventually sent out for processing during streaming
      * Example: We can think of the whole stream and buffer process as a bus station. In some bus stations, a bus 
        is not allowed to depart until a certain amount of passengers arrive or until a specific departure time. 
        Also, the passengers may arrive at different times with different speed. Neither the passengers nor the 
        bus station has control over passengers’ arrival at the station.
        * In any case, passengers who arrive earlier will need to wait until the bus station decides to send the 
          bus on its way. While passengers who arrive when the bus is already loading or when the bus has already 
          departed need to wait for the next bus.
    *  Node.js can’t control the speed or time of data arrival, the speed of the stream
      * It only can decide when it’s time to send out the data.
        * If it’s not yet time, Node.js will put them in the buffer — the “waiting area” — a small location in the 
          RAM, until it’s time to send them out for processing
  * ### Interacting with a Buffer
    * It is possible to create your own buffer
    * Different ways to create a buffer
      * // Create an empty buffer of size 10. // A buffer that only can accommodate 10 bytes.
      * const buf1 = Buffer.alloc(10);
      * // Create a buffer with content
      * const buf2 = Buffer.from("hello buffer");
    * Once your buffer has been created, you can start interacting with it
      * // Examine the structure of a buffer
      * buf1.toJSON()// { type: 'Buffer', data: [ 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ] }// an empty buffer
      * buf2.toJSON()// { type: 'Buffer',     data: [        104, 101, 108, 108, 111, 32, 98, 117, 102, 102, 101, 114      ]    }
      * // the toJSON() method presents the data as the Unicode Code Points of the characters
      * // Examine the size of a buffer
      * buf1.length // 10
      * buf2.length // 12. Auto-assigned based on the initial content when created.
      * // Write to a bufferbuf1.write("Buffer really rocks!") 
      * // Decode a buffer
      * buf1.toString() // 'Buffer rea'
      * //oops, because buf1 is created to contain only 10 bytes, it couldn't accommodate the rest of the 
        characters
      * // Compare two buffers