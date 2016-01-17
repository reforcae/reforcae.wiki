# Códigos de Status

| Iniciais        | Descrição   |       
| :-------------: |-------------|
| 1xx       | - Informações adicionais | 
| 2xx     | - Códigos de sucesso     |  
| 3xx  | - Códigos de redirecionamento      |
| 4xx | - Erros causados pelo cliente      |
| 5xx | - Erros originados no servidor       |

## 2xx

### 200 - OK
Indica que a operação indicada teve sucesso.

### 201 - Created
Indica que o recurso desejado foi criado com sucesso. Deve retornar um cabeça-
lho Location , que deve conter a URL onde o recurso recém-criado está disponível.

### 202 - Accepted

Indica que a solicitação foi recebida e será processada em outro momento. É tipi-
camente utilizada em requisições assíncronas, que não serão processadas em tempo
real. Por esse motivo, pode retornar um cabeçalho Location , que trará uma URL
onde o cliente pode consultar se o recurso já está disponível ou não.

### 204 - No Content
Usualmente enviado em resposta a uma requisição _PUT_ , _POST_ ou _DELETE_ ,
onde o servidor pode recusar-se a enviar conteúdo.

### 206 - Partial Content
Utilizado em requisições GET parciais, ou seja, que demandam apenas parte do
conteúdo armazenado no servidor (caso muito utilizado em servidores de down-
load).

## 3xx

### 301 - Moved Permanently
Significa que o recurso solicitado foi realocado permanentemente. Uma resposta
com o código 301 deve conter um cabeçalho Location com a URL completa (ou
seja, com descrição de protocolo e servidor) de onde o recurso está atualmente.

### 303 - See Other
É utilizado quando a requisição foi processada, mas o servidor não deseja enviar
o resultado do processamento. Ao invés disso, o servidor envia a resposta com este
código de status e o cabeçalho Location , informando onde a resposta do proces-
samento está.

### Not Modified

É utilizado, principalmente, em requisições GET condicionais - quando o cliente
deseja ver a resposta apenas se ela tiver sido alterada em relação a uma requisição
anterior.

### 307 - Temporary Redirect


------


