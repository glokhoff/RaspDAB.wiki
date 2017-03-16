Program Associated Data is information that, as the name implies, is somehow linked with the audio program. And as such it is logical to carry the information in the audio bitstream. ODR-PadEnc enables 2 types of program associated data: simple text ('Dynamic Label Segment') and a slideshow (using the Multimedia Object Transfer protocol). The text is read from a file and the slides from a directory. Both are encoded by ODR-PadEnc and placed in a FIFO (First In First Out) structure, one for every audio program, from where ODR-AudioEnc gets the information and includes it in the audio bitstream. 

# FIFO creation

So we first need to create the FIFO. This is done with
```
    $ mkfifo /tmp/PAD_srv1.fifo
```
You can give any name for the fifo file, but here we stick to PAD_[service name].fifo for clarity. And it is placed in the /tmp folder as it is just a conduit to transfer information from one program to another.

# DLS Text

The DLS text information is normally shown as scrolling text on the display of the receiver. Each line of text can be at maximum 128 characters. 

_More Instructions how to add PAD will follow here_