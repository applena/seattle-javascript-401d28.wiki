* buffer = mechanism for reading or manipulating streams of binary data
* binary data = 0 and 1
  * 0/1 = bit
  * ex 12 = 1100
* Character Sets
  * rules of what number represents each character
    * unicode and ASCII
    * .charCodeAt() = unicode
* Character Encoding
  * UTF-8 = characters should be encoded in bytes
  * a byte is a set of 8 digits
    * so 12 = 00001100 because it needs 8 bytes and it only has 4
* Stream
  * stream = a sequence of data moving from one point to another over time
* Buffer
  * waiting area for data that is being moved
  * a small location in RAM that is the waiting area for data to be processed
* interacting with a buffer
  * creating an empty buffer of size 10 = const buffer = Buffer.alloc(10);
  * create a buffer with content = Buffer.from('hello');
  