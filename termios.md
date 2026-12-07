# Inicio do termios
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
c_cflag: Contém flags que são relacionadas ao controle do hardware no terminal
c_lflag: Contém flags de controle de interface para o input no terminal


```
struct termios newt, oldt;
```

A criação do *newt* e *oldt*, é necessário armazenar o estado atual após as modificações, pois, ao resetar tudo, o monitor precisa retornar ao modo anterior.

```
tcgetattr(STDIN_FILENO, &oldt);
newt = oldt;
```
Este código acima, armazena o estado atual direto na struct oldt já atribuindo o valor de *oldt* em *newt*.

