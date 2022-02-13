# On idle we spin checking for the terminals. Gives us more responsiveness
# for the polled ports

void platform_idle(void)
{
#   /* We don't want an idle poll and IRQ driven tty poll at the same moment */
#   irqflags_t irq = di();
#   tty_pollirq(); 
#   irqrestore(irq);
}

* /* 0: /dev/hd		Hard disc block devices */
* /* 1: /dev/fd		Floppy disc block devices  */
* /* 2: /dev/tty	        TTY devices */
* /* 3: /dev/lpr	        Printer devices */
* /* 4: /dev/mem etc	System devices (one offs) */