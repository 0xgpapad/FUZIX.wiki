

 -----------------------------------------------------------------
*   /* 0: /dev/hd		Hard disc block devices */
*   {  hd_open,     no_close,    hd_read,   hd_write,   no_ioctl },
*   /* 1: /dev/fd		Floppy disc block devices  */
*   {  fd_open,	  no_close,    fd_read,   fd_write,   no_ioctl },
*   /* 2: /dev/tty	TTY devices */
*   {  tty_open,    tty_close,   tty_read,  tty_write,  tty_ioctl },
*   /* 3: /dev/lpr	Printer devices */
*   {  no_open,     no_close,    no_rdwr,   no_rdwr,    no_ioctl  },
*   /* 4: /dev/mem etc	System devices (one offs) */
*   {  no_open,     sys_close,   sys_read,  sys_write,  sys_ioctl  },
*   /* Pack to 7 with nxio if adding private devices and start at 8 */
