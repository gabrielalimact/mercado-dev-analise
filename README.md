## Fonte dos dados: [Survey](https://github.com/StackExchange/Survey) 
*The official repo for the Stack Overflow Developer Survey*

Para acessar os dados usados nesse projeto, use o comando a seguir fora da pasta do projeto: 

````
GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/StackExchange/Survey
````

Com ele, o *git clone* traz os JSONs, sem os arquivos grandes. 

Obs.: Só são necessários os arquivos de `/packages/archive`, copie os dados da pasta e cole em `/dados/brutos`. Ao fim do passo, terão vários `/dados/brutos/<ano>`

Dados: Stack Overflow Developer Survey, Stack Exchange Inc. Base sob a licença ODbL 1.0.