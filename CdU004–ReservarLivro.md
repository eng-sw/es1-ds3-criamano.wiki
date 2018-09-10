# CdU004 - Reservar Livro


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="https://yuml.me/diagram/scruffy/usecase/[usuario%20padrao]-(%3C%3Cabstract%3E%3E%20Reservar%20item), (Reservar%20livro)%5E(%3C%3Cabstract%3E%3E%20Reservar%20item)"/>

**Resumo**: Aplicar multa   
**Tipo**: Concreto   
**Atores**:    
 - *Primário*: Usuário Padrão  
**Relacionamentos com outros casos de uso**:  Especializa <UC003 – ReservarItem>, para <O usuário busca e seleciona o item desejado>.  

  
## Fluxo Principal de Eventos:  

Em {O usuário busca e seleciona o item desejado};  
P1: O usuário seleciona a busca de somente livros;  
P2: O sistema retorna a relação somente dos livros disponíveis e apresenta campos de busca ([RNG006](./regras_mensagens));  
P3: O usuário seleciona o livro que deseja reservar.  
P4: O sistema redireciona o usuário para a página do livro escolhido.  
P5: O usuário requisita a reserva do livro;  
P6: O sistema imprime na tela uma mensagem referente a renovação do livro ([MSG001](./regras_mensagens));  
P7:  O caso de uso retorna ao caso de uso base em {O usuário busca e seleciona o item desejado}.  


## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Usuário solicita busca por Autor  
A1.1: Após P2, o usuário preenche o campo de busca por autor e solicita a busca;  
A1.2: O sistema retorna uma lista de itens disponíveis do respectivo autor;  
A1.3: Retorna para P3.  

 
## Fluxos de Exceção:  

<a name="e1"/>  

### E1. O sistema não consegue realizar a busca dos itens disponíveis   
E1.1: Em P3.2, o sistema não consegue acessar o banco de dados;  
E1.2: O sistema imprime uma mensagem de erro para o usuário;([MSG007](./regras_mensagens#msg007))  
E1.3: O sistema redireciona o usuário para a tela home;  
E1.4: O caso de uso se encerra.  
 