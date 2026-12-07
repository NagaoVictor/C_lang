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

#### memcmp.c()
Comparar uma string com outra.
```
#include <stdio.h>
#include <string.h>

//単語の長さを比較する
int main(){
	char str1[15];
	char str2[15];
	int ret;
	

	memcpy(str1, "Hello World", 12);
	memcpy(str2, "Hello World!", 13);

	ret = memcmp(str1, str2, 15);

	if (ret > 0){
		printf("str１はstr２より大きいです\n");	
	} else if (ret < 0){
		printf("str１はstr２より小さいです\n");
	} else {
		printf("str１はstr２と等しいです\n");
	}
	
	return 0;
}	
```
