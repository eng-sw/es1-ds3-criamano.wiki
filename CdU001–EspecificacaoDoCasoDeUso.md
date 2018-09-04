# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="http://yuml.me/ifdog/diagram/usecase/[Ator Primário]-(Caso de Uso)"/>

**Resumo**: Solicitação de cadastro do usuário.  
**Tipo**: Concreto 
**Atores**:  
 - *Primário*: Usuário   
  
## Fluxo Principal de Eventos:

P1. Usuario preenche o formulário de cadastro e requisita o cadastro.  
P2. O sistema faz a validação dos dados. <br>
P3. Se os dados forem validos o sistema realiza o cadastro do usuário.   


**Resumo**: Renovar Livro  
**Tipo**: Concreto 
**Atores**:  
 - *Primário*: Usuário  
  
## Fluxo Principal de Eventos:
P1. O usuário seleciona o livro solicita a renovação.    
P2. O sistema verifica se o usuário está inadimplente.  
P3. Se o usuário não estiver inadimplente o sistema verifica se o número máximo de renovações foi atingido.  
P4. Se o número máximo não foi atingido o sistema prorroga a data de locação por mais sete dias.  

## Fluxos Alternativos:  

<a name="a1"/>    

### Usuário inadimplente 
A1.1. Se no P2 de renovar livro o usuário estiver inadimplente o sistema notifica o que não foi possível fazer a renovação. 
A1.2. O sistema notifica o valor da multa  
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