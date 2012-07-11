### Draft
This page is a stub for completion by someone who knows more than I about the subject.

### Overview
Mailboxes facilitate communication between the ARM and the VideoCore. This page lists the available mailboxes/channels.

### Mailbox registers
The following table shows the register offsets for the different mailboxes. For a description of the procedure for using these registers to access a mailbox, see [here](Accessing mailboxes).

    Mailbox Peek  Read  Write  Status  Sender  Config
       0    0x10  0x00  0x20   0x18    0x14    0x1C
       1    0x20

### Channels
The following lists the currently defined mailbox channels, with links to pages describing the format of the messages.

Mailbox 0 defines the following channels:

0: Power management  
1: [Framebuffer](http://elinux.org/RPi_Framebuffer)  
2: Virtual UART  
3: VCHIQ  
4: LEDs  
5: Buttons  
6: Touch screen  
7:  
8: [Property tags (ARM -> VC)](Mailbox property interface)  
9: Property tags (VC -> ARM)  
