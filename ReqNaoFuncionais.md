# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001. O sistema deverá ser implementado na linguagem pt-br.


## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  
* RNF002. O sistema deverá ficar disponível das 09:00 às 19:00 UTC-3. 
* RNF003. O sistema deverá realizar backups diários às 18:50 e ter acesso a estes em caso de perda ou corrupção de dados.

## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF004. O sistema deverá operar em um tempo de resposta de no máximo 60 segundos em qualquer operação. 
* RNF005. O sistema deverá responder a cliques em menos de 10 segundos.

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF006. O sistema deverá ser compatível com o navegador Chrome na versão: 68.0.3440.106  64 bits
* RNF007. O sistema deverá manter registros extensos com as alterações realizadas em cada atualização.


## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._</sub>
* RNF008. O sistema seguirá o template Business Casual que se encontra no link: https://startbootstrap.com/template-overviews/business-casual/ .

## Padrão de Navegação e Leiaute
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  
* RNF009. Tirando as telas de cadastro e login, todas as telas deverão ter o logo no topo.
* RNF010. Embaixo do logo (nas telas em que este se encontra no topo) deverá estar uma barra com as opções de navegação.
* RNF011. Para o usuário padrão, as opções devem ser: Navegar Biblioteca, Avaliar Livro, Reservar Livro, Renovar Livro, Editar Perfil: [nome do usuário], Sair.
* RNF012. Para o usuário administrativo, as opções devem ser: Navegar Biblioteca, Avaliar Livro, Cadastrar Livro, Usuários, Editar Perfil: [nome do usuário], Sair.

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  
* RNF013. Exceto pelas telas de cadastro e login, todas as navegações entre páginas deverão ser realizadas através da barra de opções que sempre estará no topo da tela.

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  
* RNF014. O sistema deverá manter uma conexão com o banco de dados Oracle do Java para armazenamento de dados como: lista de itens registrados, lista de cadastros (com todos os dados do usuário) e avaliações dos itens.
* RNF015. O sistema deverá conectar-se com o Gmail para contatar os usuários em informações como: notificações de multas e atualizações do sistema.

## Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  
* RNF00X. Descrição do requisito X.

## Interfaces de Comunicação
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  
* RNF00X. Descrição do requisito X.

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
* RNF00X. Descrição do requisito X.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
* RNF00X. Descrição do requisito X.

## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* RNF00X. Descrição do requisito X.

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  
* RNF016. O sistema deverá vir acompanhado de documentos informativos para auxílio do usuário.
* RNF017. A cada atualização, deverá ser publicado um documento com as modificações e implementações novas.
