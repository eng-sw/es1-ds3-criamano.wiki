# CdU003 - Reservar Item


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="https://yuml.me/diagram/scruffy/usecase/(Reservar%20Livro)%5E(%3C%3Cabstract%3E%3Ereservar%20item),(Reservar%20Revista)%5E(%3C%3Cabstract%3E%3Ereservar%20item),[usuario%20padrao]-(%3C%3Cabstract%3E%3Ereservar%20item)"/>

**Resumo**: Reservar Item  
**Tipo**: Abstrato  
**Atores**:    
 - *Primário*: Usuário padrão  

Link do protótipo: https://app.moqups.com/gabipastel2000@gmail.com/nlcg7Rjzfi/view/page/a452b7b97 .
  
## Fluxo Principal de Eventos:  
P1: O usuário acessa o sistema e escolhe a opção de reserva de itens([IV001](https://github.com/eng-sw/es1-ds3-criamano/blob/master/docs/prototipos/IV001.png));  
P2: O sistema realiza uma busca e retorna duas lista, uma de livros disponíveis e outra de revistas disponíveis; ([RNG005](./regras_mensagens#rng005))  
P3: O sitema apresenta os campos de busca ([RNG006](./regras_mensagens)).  
P4: {O usuário busca e seleciona o item desejado};  
P5: O sistema efetua o registro da reserva;  
P6: O caso de uso se encerra;    


## Fluxos Alternativos:  

<a name="a1"/>    

### A1. Usuário seleciona a opção de voltar do navegador.  
A1.1: A qualquer momento entre [P1](./CdU003–ReservarItem#fluxo-principal-de-eventos) e [P4](./CdU003–ReservarItem#fluxo-principal-de-eventos), o usuário seleciona a opção de voltar do navegador;  
A1.2: O sistema cancela o processo de reserva;  
A1.3: O sistema redireciona o usuário para a página anterior;  
A1.4: O caso de uso se encerra.  
  
## Fluxos de Exceção:  

<a name="e1"/>

### E1. O sistema não consegue realizar a busca dos itens disponíveis.  
E1.1: Em P2, o sistema não consegue acessar o banco de dados;  
E1.2: O sistema imprime uma mensagem de erro para o usuário;([MSG006](./regras_mensagens#msg006))  
E1.3: O sistema redireciona o usuário para a tela home;  
E1.4: O caso de uso se encerra.  
