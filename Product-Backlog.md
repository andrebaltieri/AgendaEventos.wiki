<h2 align="center">
  <img alt="BALTA.IO LOGO" src="https://baltaio.blob.core.windows.net/static/images/dark/balta-logo.svg" />
</h2>
<h2 align="center">AGENDA DE EVENTOS ONLINE | API</h2>

## **Epic 1**:
Como Organizador responsavel pela agenda de eventos online, eu preciso de um servico que me permita fazer a gestao desses eventos, de forma que eu possa oferecer de forma facil e rapida uma lista completa de eventos planejados para a comunidade, aumentando o engajamento com meu publico-alvo.

## User Stories pro Epic 1:
**`E1US1`**: Como Organizador, eu quero ver a lista completa de eventos que eu cadastrei pra facilitar meu trabalho de gestao.

**`E1US2`**: Como Organizador, eu quero ter a opcao de utilizar pesquisa por filtros na minha lista de eventos (por exemplo: id, categoria, data, local, palestrante, organizador).

**`E1US3`**: Como Organizador, eu gostaria de visualizar dados de um evento especifico pra facilitar a identificacao e ter certeza de que eu cadastrei o evento com os dados corretos.

**`E1US4`**: Como Organizador, eu quero ter a opcao de cancelar um evento que por algum motivo nao podera mais ser realizado. 

**`E1US5`**: Como Organizador, eu gostaria de visualizar a lista de participantes inscritos em determinado evento pra ter controle sobre o numero de usuarios que participarao.

**`E1US6`**: Como Organizador, eu quero ter a opcao de saber dentro de uma lista de participantes inscritos em um evento quem realmente assistiu a transmissao ao vivo. Dessa forma eu consigo refinar a estrategia de comunicacao que sera feita com esses participantes apos a conclusao do evento.

**`E1US7`**: Como Organizador, em casos de eventos que oferecam certificado de participacao, eu gostaria de ter a opcao de gerar e enviar automaticamente o certificado aos participantes que assistiram a transmissao ao vivo.

**`(sugestao de melhoria futura) E1US8`**: Como Organizador, eu gostaria que o servico exigisse a confirmacao de  cancelamento ("dois fatores") toda vez que eu pedir pra cancelar um evento, pra garantir que eu nao exclua acidentalmente um evento importante.

**`E1US9`**: Como Organizador, eu gostaria de cadastrar eventos e receber na confirmacao de cadastro um id pra controle interno, para ficar facil identificar esse evento online posteriormente.

**`E1US10`**: Como Organizador, eu preciso ter a opcao de alterar os eventos online cadastrados, porque eu certamente vou cadastrar eventos com dados incorretos em algum momento e nao posso depender dos Admins pra fazer esse tipo simples de modificacao.

**`(sugestao de melhoria futura) E1US11`**: Como Organizador, caso eu precise cancelar um evento gostaria que o servico verificasse se ja existem participantes com presenca confirmada no mesmo. Em caso positivo, gostaria que o servico enviasse um e-mail a esses participantes avisando sobre o cancelamento do evento, pra garantir que eles estejam cientes.
	

## **Epic 2**: Como Participante, eu gostaria de ter acesso de forma facil e rapida a agenda de eventos online pra me inscrever em eventos que vao manter meu conhecimento atualizado e aumentar meu networking.

**User Stories pro Epic 2:**

**`E2US1`**: Como Participante, eu gostaria de me inscrever em um ou mais eventos disponiveis na agenda, pra garantir minha vaga porque eu nao sou besta nem nada.

**`E2US2`**: Como Participante, ao me inscrever em um evento eu gostaria de receber uma confirmacao via e-mail com os detalhes do evento pra que eu possa colocar na minha agenda e nao esquecer o dia, hora e url do evento.

**`E2US3`**: Como Participante, eu quero ver a lista completa de eventos disponiveis na agenda pra que fique mais facil identificar os eventos dos quais eu gostaria de participar.

**`E2US4`**: Como Participante, eu gostaria de visualizar os dados de um evento especifico pra ter certeza de que o que vai ser apresentado nesse evento e realmente do meu interesse.

**`E2US5`**: Como Participante, eu gostaria de ter a opcao de cancelar minha participacao num evento, porque imprevistos sempre acontecem com a minha agenda atribulada, e eu fico triste porque acabo ocupando uma vaga que poderia ter sido utilizada por outra pessoa.


## **Epic 3**: Como Administrador da agenda de eventos online, eu preciso de uma area para gerir o conteudo de certas tabelas do bd, garantindo que eu faca modificacoes em registros de forma rapida e segura quando necessario.

**User Stories pro Epic 3:**

**`E3US1`**: Como Administrador, eu quero ter a opcao de criar uma nova categoria de evento sempre que algum Organizador considerar necessario.

**`E3US2`**: Como Administrador, eu preciso ter a opcao de criar um novo Organizador sempre que necessario, para dessa forma ser capaz de configurar o acesso dos usuarios responsaveis pela gestao de eventos na Agenda. Necessario definir QUAIS dados um Organizador possuira na base de dados. 

**`(sugestao de melhoria futura) E3US3`**: Como Administrador, eu preciso gerar uma URL PARA MUDANCA DE SENHA e enviar para os usuarios da Agenda que por ventura tenham esquecido suas credenciais de acesso.

**`(sugestao de melhoria futura) E3US4`**: Como Administrador, eu preciso VER A LISTA DE EVENTOS NOS QUAIS DETERMINADO PARTICIPANTE ESTA CADASTRADO, caso uma gestao da atividade desse Participante se faca necessaria.

**`(sugestao de melhoria futura) E3US5`**: CRUD para a lista de palestrantes.

**`(sugestao de melhoria futura) E3US6`**: CRUD para a lista de eventos que foram/serao apresentados por determinado palestrante (assumindo no momento o relacionamento de 1 palestrante X n eventos).

**`(sugestao de melhoria futura) E3US7`**: Como Administrador, eu gostaria de VER A LISTA DE EVENTOS QUE FORAM CRIADOS POR DETERMINADO ORGANIZADOR, caso uma gestao da atividade desse Organizador se faca necessaria.

**`E3US8`**: Como Administrador, eu gostaria de visualizar uma lista com as categorias de eventos, pra me certificar das opcoes de categoria que o Organizador vai ter na hora de cadastrar um novo evento na Agenda.

**`E3US9`**: Como Administrador, eu gostaria de excluir categorias que por algum motivo nao serao mais utilizadas na gestao de eventos. Lembrando que vai dar tela azul do Windows se a API permitir que o Administrador exclua uma categoria que ja esta associada a pelo menos um dos eventos cadastrados. ;)

**`E3US10`**: Como Administrador, eu quero alterar o titulo de uma categoria de evento que possa ter sido escrita de forma errada. Tenho consciencia de que alteracoes feitas nesse titulo vao impactar em todos os eventos ja cadastrados que por ventura estejam associados a essa categoria.

**`E3US11`**: Como Administrador, eu gostaria de ver a lista de Organizadores atualmente disponiveis na base de dados para ter um controle sobre quem esta atualmente gerindo eventos na Agenda.

**`E3US12`**: Como Administrador, eu preciso ter uma opcao para DESATIVAR O ACESSO DE UM ORGANIZADOR A AGENDA, impedindo dessa forma que ele tenha o direito de gerir eventos.

**`E3US13`**: Como Administrador, eu preciso ser capaz de REMOVER A INSCRICAO DE UM PARTICIPANTE DE UM EVENTO, se por algum motivo o cancelamento for necessario.

**`E3US14`**: Como Administrador, gostaria que fosse possivel INSCREVER UM PARTICIPANTE NUM EVENTO, para casos emergenciais em que um cadastro seja necessario.

**`(sugestao de melhoria futura) E3US15`**: Como Administrador, eu preciso ser capaz de VISUALIZAR A LISTA DE PARTICIPANTES CADASTRADOS NA AGENDA, para ter controle sobre os usuarios existentes na base de dados. Definir a lista de filtros a serem utilizados.

**`(sugestao de melhoria futura) E3US16`**: Como Administrador, eu preciso ser capaz de DESATIVAR O ACESSO DE UM PARTICIPANTE A AGENDA, impedindo dessa forma que ele tenha o direito de se inscrever em qualquer evento disponivel.

**`(sugestao de melhoria futura) E3US17`**: Como administrador eu quero supervisionar o acesso direto a base de dados, isto inclui meus próprios acessos. De forma simples e eficiente, sem muita informação como retorno.


Mais ideias:
User stories criadas pelo Brewerton:
Como administrador eu espero poder usar filtros personalizados e mais especifícos sobre palestrantes/participantes de eventos, como por exemplo: desativados, registros ativos, participação eventos abertos, área de atuação e avaliação. BUSCA DE PALESTRANTES E PARTICIPANTES POR FILTROS DIVERSOS. REMOVER E TRANSFERIR ESSA DEMANDA PARA AS USER STORIES E3US3 E E3US5.

Como administrador eu quero poder poder ter uma visão completa do histórico de eventos apresentados por um determinado palestrante. REMOVER E TRANSFERIR ESSA DEMANDA PARA A USER STORY E3US5 NO FUTURO, PORQUE ESTAMOS DECIDINDO SE TEREMOS CADASTRO DE PALESTRANTES.

Como administrador eu quero ter a liberdade de crusar informações entre palestrantes como por exemplo: Palestrantes que abordam os mesmos tópicos em suas participações, mas me limitando a 2 palestrantes no máximo. REMOVER E TRANSFERIR ESSA DEMANDA PARA A USER STORY E3US5 NO FUTURO, PORQUE ESTAMOS DECIDINDO SE TEREMOS CADASTRO DE PALESTRANTES.

Como administrador eu quero ter acesso a informações importantes (mas não confidenciais) de um determinado palestrante/participante e poder modificalas em casos especificamente necessários. MODIFICACAO DE CADASTRO DE PARTICIPANTES E PALESTRANTES. REMOVER POR DOIS MOTIVOS: SOBRE PARTICIPANTES, NAO ACHO QUE SERIA PRUDENTE ALTERAR OS DADOS CADASTRAIS DE UM USUARIO. SOBRE PARTICIPANTES, AINDA ESTAMOS DECIDINDO SE TEREMOS CADASTRO DE PARTICIPANTES.

Como administrador eu quero ter acesso a informação não mais disponíveis no sistema também. Sendo assim, as informações mais relevantes como eventos, histórico de eventos de determinado organizador, informações de um organizar e palestrante não podem ser excluídas e sim desabilitadas para o restante dos usuários que não forem administradores. EXCLUSAO NAO PODE SIGNIFICAR REMOCAO DE REGISTROS, E SIM DESATIVACAO. REMOVER PORQUE ISSO NAO E UMA FEATURE, MAS UM REQUISITO FUNCIONAL QUE PODE SER DESCRITO EM CADA UMA DAS USER STORIES QUE TRATAM DE EXCLUSAO/CANCELAMENTO.