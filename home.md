![](https://i.imgur.com/vEs9IW8.jpg)

***

**Orientando**: Igor Marini Jaekel Quevedo  
**Orientador**: Prof. Me. Angelo Gonçalves da Luz

![](https://i.imgur.com/FmLE7z9.png)


# Motivação e Justificativa

O abandono de animais se trata de um problema generalizado em centros urbanos no Brasil. Além de fazer parte de um problema urbano, esse fenômeno causa também problemas de saúde pública. A fim de contornar esses efeitos, e amenizar o sofrimento animal, diversos setores da sociedade civil, organizações governamentais (OG's) e não-governamentais (ONG's) buscam promover ações para adoção consciente de animais em situação de abandono. 

Apesar do esforço, os meios utilizados para atingir tal objetivo ainda se baseiam na informalidade ou métodos convencionais pouco efetivos. Mesmo quando apoiados por meios tecnológicos - como grupos de WhatsApp e Facebook - se carece de uma plataforma totalmente focada à causa na região. 

Tendo isso em vista, a proposta deste trabalho visa auxiliar na tarefa de divulgação de animais disponíveis para adoção através de uma plataforma focada em conectar pessoas com animais a disposição para adoção com adotantes. Trata-se de uma rede com intuito exclusivo de promover a adoção de animais, divulgação de feiras de adoção e proporcionar espaço para denúncias, isto é: a causa animal.

# Objetivos

A seguir estão discriminados os objetivos gerais e específicos da aplicação.

## Objetivo Geral

O objetivo geral do trabalho é implementar uma aplicação _mobile_ para promover a adoção responsável de animais, bem como espaços destinados a divulgação de feiras de adoção e denúncias.

## Objetivos Específicos

* Estudar a utilização do _framework_ Vue.js  
* Estudar utilização de _containers_ para estrutura da aplicação  
* Estudar implementação de banco de _cache_ :sos:  
* Elaborar diagrama ER
* Elaborar casos de uso
* Estudar acerca de tecnologias de autenticação via _web token_
* Aprimorar conhecimento sobre _API_'s de localização
* Analisar aplicações semelhantes já existentes
* Pesquisar legislação vigente a respeito de assuntos relacionados a adoção e cuidados com os animais

# Requisitos

Segue abaixo a lista de requisitos do sistema.

## Requisitos Funcionais (RF)

**RF001** - Gerenciar usuário
* Cadastrar usuário
* Editar usuário
* Deletar usuário  

**RF002** - Gerenciar animal  
* Cadastrar animal
* Editar animal
* Deletar animal  

**RF003** - Realizar pedido de adoção de um animal cadastrado
* O usuário que estiver navegando poderá visitar o perfil do animal e clicar em um botão, o qual criará um pedido de adoção que será endereçado ao dono do animal em questão. Tal solicitação poderá apenas ser aceita e vista pelo usuário autor do cadastro do animal.

**RF004** - Gerenciar eventos (apenas ONG)

**RF005** - Postar denúncia (apenas pessoas)
* O usuário poderá registrar uma denúncia e endereçá-la a uma ONG. Assim, a ONG poderá consultar a nova denúncia para, caso aceita, publicá-la no mural.

**RF006** - Postar animais achados perdidos
* O usuário poderá registrar utilizar o mural para criar uma postagem de contéudo referente a um animal achados e perdidos.

**RF007** - Possibilitar troca de mensagens entre usuários  :sos:
 * Trata-se de um sistema de mensagem com caixa de entrada e também comentários na sessão de detalhamento de animal.  
  
**RF008** - Gerar estatísticas de adoções e eventos publicados por intermédio da aplicação
*  Possibilitar retorno estatístico para eventual divulgação de dados oficiais acerca de adoções realizadas pela aplicação.

**RF009** - Compartilhamento de animais nas redes sociais
*  O usuário poderá compartilhar seus animais favoritos nas redes sociais.

**RF010** - Favoritar e desfavoritar animais
*  Os animais cadastrados na plataforma devem ter possibilidade de serem favoritados e desfavoritados pelo usuário. Os animais favoritos do usuário devem aparecer listados em tela exclusiva.

## Requisitos Não Funcionais (RNF)

**RNF001** - Autenticar _login_ via _web token_    
**RNF002** - Cadastrar apenas cães e gatos entre os animais  
**RNF003** - Uso de _framework_ Vue.js   
**RNF004** - Estrutura _back-end_ desenvolvida em Javascript com Node.js  
**RNF005** - Possibilitar ao usuário fazer _upload_ de imagens
**RNF006** - Deverá utilizar a API do Google Maps
**RNF007** - O sistema deve ser distribuído
**RNF008** - Deverá utilizar serviço em nuvem para hospedagem da API em produção.

# Sistemas semelhantes
Para fins de estudos, foram identificados dois sistemas semelhantes nas lojas Google Play e Apple Store. Abaixo, uma pequena descrição dos mesmos.

## Amigo Não Se Compra  
Trata-se de um _site_ em que ONGs e protetores de todo o Brasil podem divulgar cães e gatos para adoção. ONG's ou protetores fazem cadastro gratuitamente e podem publicar animais detalhadamente. Assim, usuários comuns interessados em ter um novo bichinho vão entrar no _site_ e fazer buscas conforme características.  

[Link](https://www.amigonaosecompra.com.br/)

## Tabela comparativa :new:

|     **Funcionalidade**     	| **Amigo Não se Compra** 	| **Adopter** 	|
|:--------------------------:	|:-------------------------:	|:-------------:	|
| Gerenciamento de animais   	|            ✅            	|      ✅      	|
| Fotos                      	|            ✅            	|      ✅      	|
| Blog exclusivo             	|            ✅            	|      ❌      	|
| Mural        	                |            ❌            	|      ✅      	|
| Comunicação intra-usuários 	|            ❌            	|      ✅      	|

**Obs.:** Adotado segundo recomendações da banca

# Diagramas de Caso de Uso
A proposta da aplicação é uma aplicação exclusiva para consulta de animais disponíveis para adoção e eventos relacionados à causa animal por intermédio de dois perfis de usuário: instituição e pessoa. Abaixo, proposta de diagrama de casos de uso.  

![](https://i.imgur.com/ruekfHM.jpg)

## Proposta de diagrama ER
Abaixo proposta de diagrama entidade-relacionamento.  
![](https://i.imgur.com/NZwy9Pg.png)  

# Tecnologias 
Segue a listagem de tecnologias escolhidas para a elaboração do projeto.

## Front-end

|   Tecnologia  	|                             Finalidade                            	|
|:-------------:	|:-----------------------------------------------------------------:	|
|     **Vue.js**    	| _Framework_ para elaboração de _interfaces_ para aplicações _web_	|
| **Apollo Client**	| Camada de comunicação com _APIs_ GraphQL pelo lado cliente      	|
|      **Sass**     	| Pré-processador de CSS                                            	|

## Back-end

|  Tecnologia  	|                                                        Finalidade                                                       	|
|:------------:	|:-----------------------------------------------------------------------------------------------------------------------:	|
|    **Node.js**   	| Plataforma assíncrona baseada em eventos para interpretação de Javascript no lado servidor                              	|
|  **Express.js**  	| _Framework_ para Node.js baseado em arquitetura de pilhas de _middlewares_                                              	|
| **GraphQL**	| Linguagem de consulta para _APIs_ baseada em estrutura de grafos :new:                                                     	|
|   **Prisma.io**  	| Camada adicionada entre o servidor e _API_ GraphQL para otimizar consultas e mapear relacionamento entre recursos (ORM) :new:	|

## Infraestrutura

|  Tecnologia  	|                                       Finalidade                                      	|
|:------------:	|:-------------------------------------------------------------------------------------:	|
|    **Docker**	| Plataforma para administração e criação de ambientes isolados baseado em _containers_	|
|     **MySQL**    	| Sistema de gerenciamento de banco de dados SQL                                        	|                       	|
|    **Heroku**    	| Plataforma em nuvem como serviço (PaaS) para hospedagem de aplicações                 	
| **Firebase**   | Plataforma da Google para, neste projeto, armazenamento de arquivos

# Cronograma

Segue abaixo o cronograma proposto para o desenvolvimento do trabalho.

|                                             	| Mar 	| Abr 	| Mai 	| Jun 	| Jul 	|
|---------------------------------------------	|-----	|-----	|-----	|-----	|-----	|
| Estudar tecnologias escolhidas              	|  ✅  	|  ✅  	|  🚧  	|  🔜  	|     	|
| Elaborar diagrama ER                        	|  ✅  	|     	|     	|     	|     	|
| Elaborar prototipação das telas             	|  ✅  	|  ✅  	|     	|     	|     	|
| [Front-end] Elaborar interface gráfica      	|     	|  ✅  	|  🚧   	| 🔜   	|     	|
| [Back-end] Implementar CRUD de animais      	|  ✅  	|     	|     	|     	|     	|
| [Back-end] Implementar CRUD de usuários     	|  ✅  	|     	|     	|     	|     	|
| [Back-end] Implementar CRUD de denúncias    	|  ✅  	|     	|     	|     	|     	|
| [Back-end] Implementar CRUD de eventos      	|  ✅  	|     	|     	|     	|     	|
| [Back-end] Implementar autenticação         	|     	|  ✅  	|     	|     	|     	|
| [Back-end] Implementar sistema de mensagens 	|     	|     	|  ❗️  	|     	|     	|
| Deploy                                      	|     	|     	|     	|  🔜  	|     	|
| Testar funcionalidades                      	|  ✅  	|  ❗️  	|  ❗️  	|  🔜  	|  🔜  	|
| Escrever artigo                             	|  ✅  	|  ✅  	|  🚧  	|  🔜  	|  🔜  	|


# Projeções futuras
* Retorno da ideia inicial de separar em aplicações _mobile_ para instituições e usuários comuns  
* Formação de um time Adopter para trabalhar no projeto (design e front-end)
* Angariar um grupo de protetores, organizações e instituições verdadeiras para testar a aplicação no seu dia-a-dia  
* Tornar o projeto _open source_
* Anexar um _blog_ acoplado ao site

# Links úteis
*  📝 [Artigo](https://www.overleaf.com/project/5c92bb8e9ad90e150b44a31c)
*  🖥 [Proposta de prototipação das telas](https://www.figma.com/file/TQo0esoqNsRb7KriMCNtQw6P/Adopter?node-id=0%3A1)

Legendas:  
✅ - Tarefa concluída  
🚧  - Tarefa em andamento  
🔜  - Tarefa a ser desenvolvida  
❗️  - Tarefa atrasada
:sos: - Incerteza / Alerta  
:new: - Novidade  