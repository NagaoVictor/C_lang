# Inicio do termios term-i-o-'s {***Term**inal-**I**nput-**O**utput*}

### Estruturas Básica Termios
```
#include <termios.h>

struct termios {
    tcflag_t c_iflag; /* Input flags */
    tcflag_t c_oflag; /* Output flags */
    tcflag_t c_cflag; /* Control flags */
    tcflag_t c_lflag; /* Local modes */
    cc_t c_line; /* Line discipline (nonstandard)*/
    cc_t c_cc[NCCS]; /* Terminal special characters */
    speed_t c_ispeed; /* Input speed (nonstandard; unused) */
    speed_t c_ospeed; /* Output speed (nonstandard; unused) */
}
```
*c_iflag*: Contém flags de controle do input do terminal
*c_oflag*: Contém flags de controle do output do terminal
*c_cflag*: Contém flags que são relacionadas ao controle do hardware no terminal
*c_lflag*: Contém flags de controle de interface para o input no terminal
c_line e c_cc: serão abordado mais abaixo
```
struct termios newt, oldt;
```

A criação do *newt* e *oldt*, é necessário armazenar o estado atual após as modificações, pois, ao resetar tudo, o monitor precisa retornar ao modo anterior.


# Caracteres Especiais de Terminal
|Character|c_cc subscript|Description| Default setting|Relevant bit-mask flags|
|---|---|---|---|-|
|CR|(none)|Carriage return|^M|ICANON, IGNCR, ICRNL,OPOST, OCRNL, ONOCR|
|DISCARD|VDISCARD|Discard output|^O|(not implemented)|
|EOF|VEOF|End-of-file|^D|ICANON|
|EOL|VEOL|End-of-line||ICANON|
|EOL2|VEOL2|Alternate end-of-line||ICANON, IEXTEN|
|ERASE|VERASE|Erase character|^?|ICANON|
|INTR|VINTR|Interrupt (SIGINT)|^C|ISIG|
|KILL|VKILL|Erase line|^U|ICANON|
|LNEXT|VLNEXT|Literal next|^V |ICANON, IEXTEN|
|NL|(none)|Newline|^J|ICANON, INLCR, ECHONL, OPOST, ONLCR, ONLRET|
|QUIT|VQUIT|Quit (SIGQUIT)|^\ |ISIG|
|REPRINT|VREPRINT|Reprint input line|^R|ICANON, IEXTEN, ECHO|
|START|VSTART|Start output|^Q |IXON, IXOFF |
|STOP|VSTOP|Stop output|^S |IXON, IXOFF|
|SUSP|VSUSP|Suspend (SIGTSTP) |^Z|ISIG|
|WERASE|VWERASE|Erase word|^W |ICANON, IEXTEN|


# Definições de Flags
|Field/Flag|Description|Default |
|---|---|-|
|c_iflag|---|---|
|BRKINT|Signal interrupt (SIGINT) on BREAK condition |on|
|ICRNL|Map CR to NL on input|on|
|IGNBRK|Ignore BREAK condition|off|
|IGNCR|Ignore CR on input|off|
|IGNPAR|Ignore characters with parity errors|off|
|IMAXBEL|Ring bell when terminal input queue is full (unused)|(on)|
|INLCR|Map NL to CR on input|off|
|INPCK|Enable input parity checking|off|
|ISTRIP|Strip high bit (bit 8) from input characters|off|
|IUTF8|Input is UTF-8 (since Linux 2.6.4)|off|
|IUCLC|Map uppercase to lowercase on input (if IEXTEN also set)|off|
|IXANY|Allow any character to restart stopped output|off|
|IXOFF|Enable start/stop input flow control|off|
|IXON|Enable start/stop output flow control|on|
|PARMRK|Mark parity errors (with 2 prefix bytes: 0377 + 0)|off|
|c_oflag|     ---    |---|
|BSDLY|     Backspace delay mask (BS0, BS1)    |BS0|
|CRDLY|     CR delay mask (CR0, CR1, CR2, CR3)     |CR0|
|FFDLY|     Form-feed delay mask (FF0, FF1)     |FF0|
|NLDLY|     Newline delay mask (NL0, NL1)    |NL0|
|OCRNL|     Map CR to NL on output (see also ONOCR)    |off|
|OFDEL|     Use DEL (0177) as fill character; otherwise NUL (0)     |off|
|OFILL|     Use fill characters for delay (rather than timed delay)    |off|
|OLCUC|     Map lowercase to uppercase on output    |off|
|ONLCR|     Map NL to CR-NL on output    |on|
|ONLRET|     Assume NL performs CR function (move to start of line)     |off|
|ONOCR|     Don’t output CR if already at column 0 (start of line)    |off|
|OPOST|     Perform output postprocessing    |on|
|TABDLY|     Horizontal-tab delay mask (TAB0, TAB1, TAB2, TAB3)     |TAB0|
|VTDLY|     Vertical-tab delay mask (VT0, VT1)    |VT0|
|c_cflag|       ---      |---|
|CBAUD|       Baud (bit rate) mask (B0, B2400, B9600, and so on)      |B38400|
|CBAUDEX|       Extended baud (bit rate) mask (for rates > 38,400)      |off|
|CIBAUD|       Input baud (bit rate), if different from output (unused)      |(off)|
|CLOCAL|       Ignore modem status lines (don’t check carrier signal)      |off|
|CMSPAR|       Use “stick” (mark/space) parity      |off|
|CREAD|       Allow input to be received      |on|
|CRTSCTS|       Enable RTS/CTS (hardware) flow control      |off|
|CSIZE|       Character-size mask (5 to 8 bits: CS5, CS6, CS7, CS8)      |CS8|
|CSTOPB|       Use 2 stop bits per character; otherwise 1      |off|
|HUPCL|       Hang up (drop modem connection) on last close      |on|
|PARENB|       Parity enable      |off|
|PARODD|       Use odd parity; otherwise even      |off|
|c_lflag|         ---        |---|
|ECHO|         Echo input characters        |on|
|ECHOCTL|         Echo control characters visually (e.g., ^L)         |on|
|ECHOE|         Perform ERASE visually        |on|
|ECHOK|         Echo KILL visually        |on|
|ECHOKE|         Don’t output a newline after echoed KILL        |on|
|ECHONL|         Echo NL (in canonical mode) even if echoing is disabled        |off|
|ECHOPRT|         Echo deleted characters backward (between \ and /)        |off|
|FLUSHO|         Output is being flushed (unused)        |-|
|ICANON|         Canonical mode (line-by-line) input        |on|
|IEXTEN|         Enable extended processing of input characters        |on|
|ISIG|         Enable signal-generating characters (INTR, QUIT, SUSP)        |on|
|NOFLSH|         Disable flushing on INTR, QUIT, and SUSP        |off|
|PENDIN|         Redisplay pending input at next read (not implemented)        |(off)|
|TOSTOP|         Generate SIGTTOU for background output (Section 34.7.1)        |off|
|XCASE|         Canonical upper/lowercase presentation (unimplemented)        |(off)|





### Métodos get e set atribute
```
#include <termios.h>
int tcgetattr(int fd, struct termios *termios_p);
int tcsetattr(int fd, int optional_actions, const struct termios *termios_p);
```
```
tcgetattr(STDIN_FILENO, &oldt);
newt = oldt;
```
Este código acima, armazena o estado atual direto na struct oldt já atribuindo o valor de *oldt* em *newt*.

