## Inicio de Conversa

<div align="justify">
Nosso App começa com as telas de apresentação e inicialização, a qual tem a proposta de colocarmos nossas informações para entrarmos dentro do app e temos acesso a todo o conteúdo.
</div>

<br>
<img src="https://github.com/user-attachments/assets/fbb5493f-9fe1-45a2-b4a2-36bab6fa95ea" width="800px" height="600px">

## Tela Inicial (Login e Cadastro)

<div align="justify">
Na tela de Login, o usuário é solicitado a inserir seu e-mail e senha nos respectivos campos. Abaixo desses campos, há um botão verde destacado, intitulado "Entrar", que, ao ser pressionado, direciona o usuário para a tela Home, permitindo o acesso ao sistema. Caso o usuário ainda não possua uma conta, ele pode selecionar o botão "Criar minha conta", que o redireciona para a tela de Cadastro. Além disso, existe um link para recuperação de senha, posicionado na parte inferior da tela, que facilita o acesso à funcionalidade de redefinição de senha (ilustrativo por enquanto).
<br><br>
A tela de Cadastro é destinada à criação de novas contas. Nessa interface, o usuário deve preencher três campos: nome, e-mail e senha. Após o preenchimento, ao clicar no botão verde "Cadastrar", ele será automaticamente redirecionado para a tela de Login, onde poderá utilizar suas novas credenciais para acessar o sistema. Para os usuários que já possuem uma conta e chegaram a essa tela de cadastro por engano, há a opção "Acessar minha conta", que os leva de volta para a tela de Login, sem a necessidade de criar uma nova conta.
<br><br>
<b>Em termos de fluxo</b>, o usuário pode navegar da tela de Login para a tela Home após a autenticação ou ser redirecionado para a tela de Cadastro ao optar por criar uma conta. Na tela de Cadastro, após o registro, o usuário retorna à tela de Login para efetuar o acesso com as novas credenciais. Caso o usuário já tenha uma conta, ele pode optar por voltar diretamente para a tela de Login sem passar pelo processo de registro.
</div>

<br> <br>
<img src="https://github.com/user-attachments/assets/30ebbce7-eb6b-45f8-9e65-10dc44008c15" width="800px" height="600px">

## Tela Home

<div align="justify">
Nesta tela o usuário é apresentado com uma mensagem de boas-vindas personalizada, onde o nome dele é exibido. Abaixo da saudação, há um campo de pesquisa que permite ao usuário procurar por eventos de forma direta. Ao lado do campo de busca, há um ícone de lupa para iniciar a pesquisa.

Abaixo do campo de pesquisa, estão disponíveis várias categorias de eventos, dispostas em blocos com ícones e números indicando a quantidade de eventos em cada categoria. Cada bloco de categoria permite ao usuário explorar diferentes tipos de eventos ao clicar, facilitando a navegação e a busca por temas específicos de interesse.

Na parte inferior da tela, há uma barra de navegação com dois ícones: um para "Sair" e outro para retornar à tela **Home**, o que oferece uma navegação rápida entre as principais opções do aplicativo. 

O fluxo nessa tela é simples: o usuário pode buscar eventos diretamente usando o campo de pesquisa ou explorar eventos por categorias específicas. Caso precise sair do aplicativo, o botão "Sair" está sempre acessível, assim como o botão "Home" para retornar ao ponto inicial.
</div>

<br> <br>
<img src="https://github.com/user-attachments/assets/90c4f657-9d60-497f-aaed-34158d0f67ea" width="800px" height="600px">

## Tela Categorias

<div align="justify">
Está tela é onde são exibidos detalhes de eventos específicos de uma determinada categoria. Cada evento é mostrado em formato de cartão, com uma imagem destacada na parte superior, representando o evento. Abaixo da imagem, há uma área em destaque com fundo vermelho onde serão exibidos o nome e a data do evento, facilitando a visualização rápida dessas informações.
<br><br>
Os cartões de evento são apresentados em uma lista vertical, permitindo ao usuário rolar a tela para ver mais eventos da mesma categoria. A organização é simples e clara, focando na exibição de detalhes essenciais como imagem, nome e data.
<br><br>
O fluxo dessa tela permite ao usuário explorar eventos dentro de uma categoria específica, visualizando rapidamente os eventos disponíveis. Para saber mais ou interagir com um evento específico, o usuário pode clicar em cada cartão, o que presumivelmente o levará a uma página com mais informações detalhadas sobre o evento selecionado.
</div>

<br><br>
<img src="https://github.com/user-attachments/assets/facb239d-986f-4221-88ec-4ffb8b15be48" width="800px" height="600px">

## Tela Destalhes (Evento)

<div align="justify">

A imagem exibe uma tela de detalhes de um aplicativo, onde há uma foto ilustrativa simulando um evento. No topo da interface, está indicado um botão "Voltar", que facilita a navegação, permitindo que o usuário retorne à página anterior. Abaixo da imagem, há campos para "Nome" e "Data", ainda não preenchidos, seguidos de um texto explicativo.
<br><br>
Na parte inferior da tela, há um botão verde intitulado "Mais Informações", o qual, ao ser clicado, direciona o usuário para o site oficial, permitindo o acesso a mais detalhes sobre o tema discutido. O fluxo de navegação é simples, com a opção de voltar ou seguir para informações adicionais através do botão destacado.
</div>


<br> <br>







<img src="https://github.com/user-attachments/assets/3a9c08c8-31a2-4332-86de-9d18f725a714" width="800px" height="600px">

## Navegação (Idealização)

<div align="justify">
O fluxo de navegação do aplicativo, começa pelo login até o acesso a detalhes específicos de eventos. Aqui está uma descrição detalhada do processo de navegação:
</div>

<br>

- <h3>1.Login e Cadastro:</h3> A jornada do usuário inicia na tela de login, onde ele pode inserir suas credenciais. Alternativamente, há a opção para acessar a tela de cadastro, permitindo que novos usuários criem uma conta fornecendo informações básicas como nome e senha.

- <h3>2.Home:</h3> Após o login ou cadastro, o usuário é recebido pela tela de boas-vindas, que saúda o usuário pelo nome e oferece uma visão geral dos serviços do aplicativo através de ícones de categorias, como se estivesse personalizado conforme as preferências do usuário. Nessa tela, o usuário pode acessar diferentes categorias ou serviços oferecidos pelo app. Além de possuir uma barra de pesquisa que pode ser usada para encontrar algum evento específico.

- <h3>3.Categorias:</h3> Durante a tela de Home ao clicar em uma categoria será encaminhado para a terceira tela de categorias, onde dependendo da categoria correspondente, vai possuir alguns eventos específicos sobre aquela categoria de forma que ao selecionar um será encaminhado para a próxima página.

- <h3>4.Detalhes do Evento:</h3> Ao selecionar um evento específico na tela anterior, o usuário é levado para a tela de detalhes do evento. Aqui, informações mais detalhadas são apresentadas, como a descrição do evento, data, local e outros detalhes pertinentes. Na parte inferior da tela de detalhes, há um botão "Mais Informações" que, direciona o usuário para uma fonte externa onde ele pode obter informações mais aprofundadas sobre o evento em seu site externo.

<br>

Seguindo essa ídeia de navegação garante que o usuário tenha um caminho lógico e fácil de seguir, desde o login até o acesso a informações específicas de eventos, facilitando a interação com o aplicativo e a busca por conteúdos de interesse. Vale lembrar que a navegação mostrada possui voltar para a tela anterior também.
