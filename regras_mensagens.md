# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001  
Ao reservar um item é gerada uma data prevista (dd/mm/yyyy) de devolução que será a data máxima para entrega do item, ao ser excedida é aplicada multa.

### RNG002  
Itens em atraso são itens do acervo que foram reservados e não foram entregues na data prevista de devolução.

### RNG003
A multa é aplicada em um item. Ela é calculada com base nos dias de atraso de cada um dos itens. A cada dia que se passou do dia previsto para entrega a multa é incrementada em R$ 1,00. 

### RNG004
Todo dia de semana às 09:00HS horário de Brasília, o relógio iniciará a verificação e aplicação de multas.


### RNG005 
Um item disponível é aquele que não está reservado por outro usuário. 
### RNG006 
Existem campos de busca: Título, editora e data de lançamento. Também há específicos para livros e revistas. Os específicos de livros são: ISBN, autor e gênero. Os de revistas são: Matéria destaque.

### RNG007
O email enviado pelo sistema para o usuario padrão que possui itens em atraso contém saudação, o nome do usuário padrão, uma lista dos itens em atraso do usuário([RNG002](./regras_mensagens#rng002)) com o valor da multa individual de cada um e o saldo total das multas dos itens em atraso do usuário padrão. O email será enviado através do servidor de email Gmail([RNF011](./ReqNaoFuncionais)). O texto do email será no formato RTF(Rich Text Format).

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
“A reserva expira em 7 dias, o livro deve ser entregue ou renovado até a data correspondente.”.
### MSG002:    
“Prezado,  
O sitema meLivra informa que os itens a seguir constam atrasados no sistema:  
Nome do item1     R$ XX,XX  
Nome do item2     R$ XX,XX  
Nome do item3     R$ XX,XX  
.  
.   
.  
Nome do itemN     R$ XX,XX  
Valor Total:  R$ XX,XX  
Favor devolver os itens supracitados e quitar o débito.  
  
Atenciosamente,   
Equipe meLivra  
  
### MSG003:  
“Erro em Relógio ao iniciar o processo de avaliação de multas.”  
### MSG004:  
“Erro em Relógio ao acessar o sistema de e-mails.”  
### MSG005:  
“Erro, não tivemos êxito em notificá-lo via e-mail. Por favor verificar o mesmo.”  
### MSG006:  
“Erro, não foi possível fazer a busca por itens disponíveis, tente mais tarde.”  
### MSG007:  
“Erro, não foi possível efetuar a reserva, tente mais tarde.”  
### MSG008
"Não há nenhum livro em atraso"

