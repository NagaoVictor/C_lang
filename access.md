# Abrindo ou Dispositivo open()
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>

int main(){
    int fd = open(const char *pathname, int flags, ... /* mode_t mode */);
    if (fd < 0){
        printf("Error");
        return EXIT_FAILURE;
    }
    
    close(fd);
}
```
Estrutura básica para abertura de arquivos.

**Pathname**: O pathname é o local do arquivo.
**Flags**: As flags são quais modos de uso do arquivo será aberto esse descritor de arquivo.
**Mode**: O mode é quais permissões serão dadas.

|**Flag**|**Purpose**|**SUS**|
|-|---|---|
|O_RDONLY| Open for reading only|v3|
|O_WRONLY|Open for writing only|v3|
|O_RDWR|Open for reading and writing|v3|
|----|----|----|
|O_CLOEXEC|Set the close-on-exec flag (since Linux 2.6.23)|v4|
|O_CREAT|Create file if it doesn’t already exist|v3|
|O_DIRECT|File I/O bypasses buffer cache||
|O_DIRECTORY|Fail if pathname is not a directory |v4|
|O_EXCL|With O_CREAT: create file exclusively|v3|
|O_LARGEFILE|Used on 32-bit systems to open large files||
|O_NOATIME|Don’t update file last access time on read() (since Linux 2.6.8)||
|O_NOCTTY|Don’t let pathname become the controlling terminal|v3|
|O_NOFOLLOW|Don’t dereference symbolic links|v4|
|O_TRUNC|Truncate existing file to zero length|v3|
|---|---|---|
|O_APPEND|Writes are always appended to end of file|v3|
|O_ASYNC|Generate a signal when I/O is possible||
|O_DSYNC|Provide synchronized I/O data integrity (since Linux 2.6.33)|v3|
|O_NONBLOCK|Open in nonblocking mode|v3|
|O_SYNC|Make file writes synchronous|v3|

Apos o uso do ```open()```, é necessário o encerramento do file descriptor usando o método ```close()```

# Lendo Arquivos read()
```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <string.h>

#define SIZE 1024

int main(){
    
    char buffer[SIZE];
    memset(buffer, 0, sizeof(buffer));
    
    int fd = open(const char *pathname, int flags, ... /* mode_t mode */);
    if (fd < 0){
        printf(stderr, "Open Error");
        return EXIT_FAILURE;
    }

    ssize_t reader = read(int fd, void *buffer, size_t count);
    if (reader < 0){
        fprintf(stderr, "Read Error");
    }
}

    close();
```

**fd**: File Descriptor é o arquivo aberto com o método ```open()```.
**buffer**: O buffer é o local onde carregará algo para ser lido, será necessário criar um array, que neste caso é o ```buffer[SIZE]```.
**count**: O tamanho do buffer.

OBS:
```
#include <string.h>

memset(buffer, simbolo_de_substituição, tamanho_do_buffer);
```
Se o memset nao for utilizado para zerar todo o array, ele carregará todo lixo de memória mantida nele.

















