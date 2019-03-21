![](https://github.com/javielrezende/ajudequemajuda/raw/master/arquivos/logo_senac.png)  

***

**Orientando**: Igor Marini Jaekel Quevedo  
**Orientador**: Prof. Me. Angelo Gonçalves da Luz

![](https://i.imgur.com/rzhW7B3.png)


# Motivação e Justificativa

O abandono de animais se trata de um problema generalizado em centros urbanos no Brasil. Além de fazer parte de um problema urbano, esse fenômeno causa também problemas de saúde pública. A fim de contornar esses efeitos, e também amenizar o sofrimento animal, diversos setores da sociedade civil, organizações governamentais (OG's) e não-governamentais (ONG's) buscam promover ações para adoção consciente de animais em situação de abandono. 

Apesar do esforço, os meios utilizados para atingir tal objetivo ainda se baseiam na informalidade ou métodos convencionais pouco efetivos. Mesmo quando apoiados por meios tecnológicos - como grupos de WhatsApp e Facebook - se carece de uma plataforma _mobile_ focada à causa na região. 

Tendo isso em vista, a proposta deste trabalho visa auxiliar na tarefa de divulgação de animais disponíveis para adoção através de uma plataforma focada em conectar pessoas com animais a disposição para adoção com adotantes. Trata-se de uma rede com intuito exclusivo de promover a adoção de animais, divulgação de feiras de adoção e proporcionar espaço para denúncias.

# Objetivos

A seguir estão discriminados os objetivos gerais e específicos da aplicação.

## Objetivo Geral

O objetivo geral do trabalho é implementar uma aplicação _mobile_ para promover a adoção responsável de animais, bem como espaços destinados a divulgação de feiras de adoção e denúncias.

## Objetivos Específicos

* Estudar a utilização do _framework_ React.js
* Estudar a utilização da biblioteca de desenvolvimento _mobile_ híbrido React Native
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
**RF005** - Registrar denúncia (apenas pessoas)
* O usuário poderá registrar uma denúncia e endereçá-la a uma ONG. Assim, a ONG poderá consultar a nova denúncia para, caso aceita, publicá-la no mural. 

**RF006** - Possibilitar troca de mensagens entre usuários    
 * Trata-se de um sistema de mensagem com caixa de entrada. 
  
**RF007** - Conectividade com _internet_  
**RF008** - Gerar estatísticas de adoções e eventos publicados por intermédio da aplicação
*  Possibilitar retorno estatístico para eventual divulgação de dados oficiais acerca de adoções realizadas pelo aplicativo.

## Requisitos Não Funcionais (RNF)

**RNF001** - Autenticar _login_ via _web token_    
**RNF002** - Cadastrar apenas cães e gatos entre os animais  
**RNF003** - Compatibilidade com sistemas Android e iOS  
**RNF004** - Uso de _frameworks_ React.js e React Native   
**RNF005** - Possibilidade de cadastro autenticado com API do Facebook  
**RNF006** - Estrutura _back-end_ desenvolvida em Javascript com Node.js  
**RNF007** - Possibilitar ao usuário fazer _upload_ de fotos no mural de denúncias

# Sistemas semelhantes
Para fins de estudos, foram identificados dois sistemas semelhantes nas lojas Google Play e Apple Store. Abaixo, uma pequena descrição dos mesmos.

## Adopets
Trata-se de um sistema _web_, utilizado nos Estados Unidos, para auxiliar abrigos e instituições a cadastrar animais para adoção.

### Qual o diferencial em relação ao Adopter?
O sistema Adopets tem seu foco em instituições adotantes, não possibilitando ao usuário comum de cadastrar animais. Isso limita a participação das pessoas na rede, as quais muitas vezes encontram um animal e querem disponibilizar para adoção. 
Além disso, uma gama maior de animais é disponibilizada no Adopets, como coelhos, pássaros, etc enquanto o foco do Adopter é apenas cães e gatos. Isso devido ao panorama no Brasil ser muito diferente dos EUA, pois a questão do abandono nos países subdesenvolvidos é maior que a de países desenvolvidos.

Link: https://www.adopets.org/

## Adote Pets
Esse sistema se trata de uma aplicação _mobile_ para publicação de animais para adoção. Foi analisado uma grande quantidade de _reviews_ negativos em relação a essa plataforma.

Link: http://adotepets.com/

# Diagramas de Caso de Uso
A proposta da aplicação é uma aplicação exclusiva para consulta de animais disponíveis para adoção e eventos relacionados à causa animal por intermédio de dois perfis de usuário: instituição e pessoa. Abaixo, proposta de diagrama de casos de uso.  

![](https://i.imgur.com/ruekfHM.jpg)

## Proposta de diagrama ER
Abaixo proposta de diagrama entidade-relacionamento.  
![](https://i.imgur.com/hcKiHjL.png)

# Tecnologias 
Segue a listagem de tecnologias escolhidas para a elaboração do projeto.
* Node.js - _Engine_ para interpretar código Javascript para utilização no _back-end_
* Express.js - _framework_ para Node.js
* React Native - _framework_ para elaboração de aplicativos híbridos utilizando Javascript
* MongoDB - Banco de dados não-relacional orientado a documentos BSON

# Cronograma

Segue abaixo o cronograma proposto para o desenvolvimento do trabalho.

|                                                      | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|------------------------------------------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Inicialização do repositório                         |  ✓  |     |     |     |     |     |     |     |     |     |
| Estudar tecnologias escolhidas                       |     |  ✓  |  ✓  |  ✓ |  ○  |  ■  |     |     |     |     |
| Elaborar diagrama ER                                 |     |  ✓  |     |     |     |     |     |     |     |     |
| Elaborar fluxo de telas                              |     |     |     |     |  ○   |     |     |     |     |     |
| Elaborar interface gráfica                           |     |     |     |  ✓  |  ○  |  ■  |  ■  |     |     |     |
| Implementar CRUD de animais                          |     |  ✓  |  ✓   |  ✓   |     |     |     |     |     |     |
| Implementar CRUD de usuários                         |     |     |  ✓   |     |     |     |     |     |     |     |
| Implementar sistema de login autenticado             |     |     |  ✓  |     |     |     |     |     |     |     |
| Implementar sistema de comunicação intra-usuários    |     |     |     |     |     |  ■  |     |     |     |     |
| Implementar filtros de busca                         |     |     |     |     |     |     |  ■  |     |     |     |
| Implementar espaço de divulgação de eventos e feiras |     |     |     |     |     |     |     |  ■  |     |     |
| Implementar espaço para denúncias                    |     |     |     |     |     |     |     |  ■  |     |     |
| Hospedar sistema em servidor em nuvem                |     |     |     |  ✓  |     |     |     |     |     |     |
| Testar funcionalidades                               |     |  ■  |  ■  |  ■  |  ■  |  ■  |  ■  |  ■  |  ■  |  ■  |
| Elaborar relatório                                   |     |  ○  |  ■  |  ■  |    |   |   |   |   |   |


Legenda:  
✓ - Tarefa concluida  
○ - Tarefa em andamento  
■ - Tarefa a ser desenvolvida
x - Tarefa em atraso