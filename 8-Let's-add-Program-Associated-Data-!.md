Program Associated Data is information that, as the name implies, is somehow linked with the audio program. And as such it is logical to carry the information in the audio bitstream. ODR-PadEnc enables 2 types of program associated data: simple text ('Dynamic Label Segment') and a slideshow (using the Multimedia Object Transfer protocol). The text is read from a file and the slides from a directory. Both are encoded by ODR-PadEnc and placed in a FIFO (First In First Out) structure, one for every audio program, from where ODR-AudioEnc gets the information and includes it in the audio bitstream. 

# FIFO creation

So we first need to create the FIFO. This is done with
```
    $ mkfifo /tmp/PAD_srv1.fifo
```
You can give any name for the fifo file, but here we stick to PAD_[service name].fifo for clarity. And it is placed in the /tmp folder as it is just a conduit to transfer information from one program to another.

# DLS Text

The DLS text information is normally shown as scrolling text on the display of the receiver. Each line of text can be at maximum 128 characters, though some receivers are known not to be able to display all 128. Also some receivers seem to show one character more than what is included in the text file, which seems to be from the previous DLS text. These are just annoying software bugs in the receivers, but you may want to prepare your texts for it by always sending the same length - less that 128 characters (actually, shorter is better as scolling will take less time) - and always having a 'space' character at the end to cover up any text still left in the memory.

We'll first create a directory for the PAD and DLS:
```
    $ mkdir PAD
    $ chdir PAD
    $ mkdir DLS
```
In this directory you can place the text files to be carried as DLS. Here we call them DLS1.txt and DLS2.txt.

# MOT slides

In the directory PAD we also create the MOT directory:
```
    $ mkdir MOT
```
In this directory you can place .jpg or .png files with a size of maximum 50 kbytes, and dimensions of 320 by 240 pixels. Typically just a single slide is put here, with the station logo, but you can add more if you want to. These will be carried in a caroussel, just like the DLS text. We call the slide logo.jpg. It's good practice to add a description file, called logo.jpg.sls_params . This is a simple text file with e.g. the following content:
```
    # this slide is in category #1 and slide #1 within this category
    CategoryID/SlideID=1 1
    # the used category #1 gets named
    CategoryTitle=Station Logo

    # a URL is provided where further information can be found
    ClickThroughURL=http://wiki.opendigitalradio.org/ODR-PadEnc
    # provide an alternative location for this slide
    AlternativeLocationURL=http://wiki.opendigitalradio.org/logo.jpg
```
This will enable more advanced receivers to keep a categorized selection of slides in memory, e.g. the logo, news pages etc.

# Including PAD in the audio stream