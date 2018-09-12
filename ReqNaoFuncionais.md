# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001.  O sistema deverá possuir um design responsivo para que as páginas se adequem a diferentes plataformas, funcionando tanto em desktops quanto em laptops e tecnologias mobile (smartphone e tablet).  

## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  
* RNF002. O sistema deverá ficar disponível das 09:00 às 19:00 UTC-3.  
* RNF003. O sistema deverá realizar backups diários às 18:50 de dados como: itens do acervo, usuários cadastrados, avaliações e registros de multas. Deverá ter acesso a estes em caso de perda ou corrupção de dados.  

## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF004. O sistema deverá operar em um tempo de resposta de no máximo 60 segundos em qualquer operação. 
* RNF005. O sistema deverá responder a cliques em menos de 10 segundos.

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF006. O sistema deverá ser compatível com o navegador Chrome na versão: 68.0.3440.106  64 bits.  

## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._</sub>
* RNF007. O sistema seguirá o template Business Casual que se encontra no link: https://startbootstrap.com/template-overviews/business-casual/ .

## Padrão de Navegação e Leiaute
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  
* RNF008. Tirando as telas de cadastro e login, todas as telas deverão ter o logo no topo.
* RNF009. Embaixo do logo (nas telas em que este se encontra no topo) deverá estar uma barra com as opções de 

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  
* RNF010. Exceto pelas telas de cadastro e login, a navegação entre as páginas diferentes deverá ser disponibilizada pela barra de opções que estará no topo da tela. Isto é, se um usuário desejar sair de sua página para entrar em qualquer outra, ele sempre poderá realizar isso com um clique só no nome da página que deseja visitar, que estará na barra de opções.

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  
* RNF011. O sistema deverá conectar-se com o Gmail para contatar os usuários em informações como: notificações de multas, de prazos e referentes às atualizações do sistema.

## Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  
* RNF012. O servidor principal deverá ficar em Canoas/RS.
* RNF013. Deverá haver um servidor de backup em São Paulo/

## Interfaces de Comunicação
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  
* RNF019. O usuário deverá conectar-se ao servidor por meio de um navegador de internet.

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
* RNF014. O sistema deverá ser freeware: gratuíto para uso academico.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
* RNF015. Se distribuído monetariamente, o sistema acompanhará garantia de 1 ano. Defeitos apresentados neste período serão consertados sem que haja cobrança.


## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* RNF016. O sistema deverá ser implementado na linguagem pt-br.

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  
* RNF017. O sistema deverá vir acompanhado de documentos informativos para auxílio do usuário. Estes documentos deverão descrever todas as funções do sistema em tutoriais detalhados.
* RNF018. A cada atualização, deverá ser publicado um documento com as modificações e implementações novas. Este deverá descrever todas as diferenças entre as versões pré e pós atualização.
