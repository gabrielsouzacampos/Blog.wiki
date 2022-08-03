## # Seja bem vindo ao nosso Blog!

Este projeto fictício simula a criação de um blog com todas as suas devidas funcionalidades. Levando em sua simulação a pratica de:
* Modelagem do banco de dados; 
* Estrutura do projeto, tanto backend como frontend;
* Desenvolvimento de seu código assim como tomar suas decisões técnicas;
* Documentação de como o projeto foi realizado;

Buscando as melhores soluções para a realização deste projeto foi decidido as seguintes tecnologias para o desenvolvimento.
* **Banco de Dados**: por seu alto desempenho foi escolhido o banco de dados Oracle para a armazenagem dos dados da aplicação;
* **Backend**: por ser uma linguagem fortemente tipada e seus diversos benefícios foi decidido a linguagem C# através do framework .Net 6. Está parte do desenvolvimento será realizada a aplicação de Web API, onde é realizado o acesso a dados sendo possível a união de todo frontend;
* **Frontend**: por seu alto uso no mercado, comunidade robusta e seus diversos outros benefícios foi decidido os frameworks React para o Web Site e React Native para o Mobile do projeto. Está parte do desenvolvimento será responsável pela a visualização dos dados cadastrados na aplicação;


## # Objetivo

Este projeto tem como objetivo a pratica e aprendizado de diversas partes do desenvolvimento de aplicações Web. Onde será de maior foco em habilidades como codificação, testes unitários, documentação etc.


## # Requisitos

* O sistema deverá ter 3 perfis de acesso sendo **Usuário**, **Autor** e **Administrador**, onde todos devem realizar o seu respectivo login para a utilização do sistema.
* O perfil de usuário terá permissão apenas de acesso ao sistema para visitação;
* O perfil de autor terá permissão para a visitação e a criação e edição de Posts e Tags;
* O perfil de Administrador terá todas as permissões anteriores além da criação de novos usuários e categorias;
* Cada Post deverá pertencer a uma categoria especifica;
* Cada Post terá ter N Tags e cada Tag pode pertencer a N Posts;
* Cada Post deve ter apenas um Autor e um Autor pode ter vários Posts disponibilizados na plataforma; 
* Cada Usuário deve ter a opção de personalização da sua conta, onde poderá obter sua descrição e foto;

A seguir será detalhado a forma de desenvolvimento de todo o Blog e sua devida documentação de todas as suas etapas.