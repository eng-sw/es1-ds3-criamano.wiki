# CdU002 - Aplicar multa


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="https://yuml.me/diagram/scruffy/usecase/[relogio]-(Aplicar%20Multa),(Aplicar%20Multa)%3E(Enviar%20email%20de%20Aviso)"/>

**Resumo**: Aplicar multa   
**Tipo**: Concreto   
**Atores**:    
 - *Primário*: Relogio  
  
## Fluxo Principal de Eventos:
P1: O relógio inicia o processo de avaliação de multas. ([RNG004](./regras_mensagens#rng004));  
P2: O sistema realiza uma busca dos itens reservados e retorna a relação dos itens com suas respectivas datas de entrega;  
P3: O sistema verifica os prazos de entrega dos itens dos usuários ([RNG001](./regras_mensagens#rng001));  
P4: O sistema gera uma lista dos itens em atraso ([RNG002](./regras_mensagens#rng002));  
P5: O sistema relaciona os atrasos com seus respectivos usuários;  
P6: O sistema calcula o valor da multa ([RNG003](./regras_mensagens#rng003));  
P7: O sistema envia para cada usuário seus títulos em atraso e o valor da multa (Inclui ([CdU002](./CdU002–EnviarEmailDeAviso)) - Enviar email de aviso) ([RNG007](./regras_mensagens#rng007)).  
P8: O caso de uso se encerra.  
    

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