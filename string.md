# Pequenas Aplicações de Strings

Para usar a biblioteca, precisa adicionar o cabeçalho abaixo
```
#include <string.h>
```
Para evitar *Buffer Overflow*, sempre use metodos que contém o n no centro da palavra, por exemplo, ao invés de usar
```strcpy()``` use ```strncpy()```. 


#### strlen()
Vamos começar um método muito util ```strlen()```. Ela conta a quantidade de caracteres no array. Ele usa uma contagem um à um até chegar no ```EOF``` denominado ```'\0'```.

```
#include <stdio.h>
#include <string.h>

int main(){
	char len[] = "Victor's style";
	printf("The length of given string = %d\n", strlen(len));
	return 0;
}
```

#### strncpy()
Para copiar uma palavra um variável.
```
#include <stdio.h>
#include <string.h>

int main(){
	char src[20];
	char dest[50];

	memset(dest, '\0', sizeof(dest));
	strcpy(src, "Hello my friends");
	strncpy(dest,src,10);

	printf("Final copied string: %s\n", dest);

	return 0;

}
```
#### memset()
Caso queira substituir os caracteres por algum outro caractér.
```
#include <stdio.h>
#include <string.h>

int main(){
	char str[15];
	strcpy(str, "Hello world");
	puts(str);

	memset(str, '#', 7);
	puts(str);
		
	return 0;

}
```