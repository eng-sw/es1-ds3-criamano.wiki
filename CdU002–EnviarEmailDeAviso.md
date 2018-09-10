# CdU002 - Enviar Email De Aviso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

<img src="https://yuml.me/diagram/scruffy/usecase/[relogio]-(Aplicar%20Multa),(Aplicar%20Multa)%3E(Enviar%20email%20de%20Aviso),[relogio]-(Notificar%20Prazo),(Notificar%20Prazo)%3E(Enviar%20email%20de%20Aviso)"/>

**Resumo**: Enviar Email de Aviso   
**Tipo**: Concreto   
**Atores**:    
 - *Primário*: Relogio  
  
## Fluxo Principal de Eventos:
P1: O relógio acessa o Sistema de Emails;  
P2: O relógio envia o email para os respectivos usuários;  
P3: O caso de uso se encerra;  

## Fluxos Alternativos:  

<a name="a1"/>    
 

## Fluxos de Exceção:  

<a name="e1"/>

### E1: Sistema de Emails indisponível.  
E1.1: Em P1, ao tentar acessar o Sistema de Emails o mesmo se encontra indisponível;  
E1.2: O sistema imprime uma mensagem de erro para o adm; ([MSG004](./regras_mensagens#msg004))  
E1.3: O caso de uso se encerra.  

### E2: O Sistema de Emails retornou o email enviado.  
E2.1: Após P2, ao enviar o email para o usuario, o Sistema de Emails retorna o email enviado pelo sistema;  
E2.1: O sistema envia uma mensagem de notificação para o usuário padrão verificando o email cadastrado; ([MSG005](./regras_mensagens#msg005))  
E2.2: O caso de uso se encerra.  
