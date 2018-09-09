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
P3.1: O usuário seleciona a busca de somente livros;  
P3.2: O sistema retorna a relação somente dos livros disponíveis e apresenta campos de busca ([RNG004](./regras_mensagens#rng004)) ;  
P3.3: O usuário seleciona o livro que deseja reservar.  
P3.4: O sistema redireciona o usuário para a página do livro escolhido.  
P3.5: O usuário requisita a reserva do livro;  
P3.6: O sistema imprime na tela uma mensagem referente a renovação do livro ([MSG001](./regras_mensagens#msg001)) ;  
P3.7:  O caso de uso retorna ao caso de uso base em {O usuário busca e seleciona o item desejado}.  


## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Titulo do fluxo
A1.1. Passo do fluxo alternativo.  
A1.2. Passo do fluxo alternativo.   
A1.3. Passo do fluxo alternativo.  

<a name="a2"/>

### A2. Título do fluxo.
A2.1. Passo do fluxo alternativo.  
A2.2. Passo do fluxo alternativo.  
A2.3. Passo do fluxo alternativo.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Título do fluxo.  
E1.1. Passo do fluxo.  
E1.2. Passo do fluxo.  
E1.3. Passo do fluxo.  