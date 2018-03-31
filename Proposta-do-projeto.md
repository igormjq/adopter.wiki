# Motivação e Justificativa
O abandono de animais se trata de um problema generalizado em centros urbanos no Brasil. Além de fazer parte de um problema urbano, esse fenômeno causa também problemas de saúde pública. A fim de contornar esses efeitos, e também amenizar o sofrimento animal, diversos setores da sociedade civil, organizações governamentais (OG's) e não-governamentais (ONG's) buscam promover ações para adoção consciente de animais em situação de abandono. 

Apesar do esforço, os meios utilizados para atingir tal objetivo ainda se baseiam na informalidade ou métodos convencionais pouco efetivos. Mesmo quando apoiados por meios tecnológicos - como grupos de WhatsApp e Facebook - ainda não existe uma plataforma moderna e de boa usabilidade exclusivamente voltada à causa. 

Tendo isso em vista, a proposta deste trabalho visa auxiliar na tarefa de divulgação de animais disponíveis para adoção através de uma plataforma focada em conectar pessoas com animais a disposição para adoção com adotantes. Trata-se de uma rede com intuito exclusivo de promover a adoção de animais, divulgação de feiras de adoção e proporcionar espaço para denúncias.

# Objetivos

## Objetivo Geral

O objetivo geral do trabalho é implementar uma aplicação _mobile_ para promover a adoção responsável de animais, bem como espaços destinados a divulgação de feiras de adoção e denúncias.

## Objetivos Específicos

* Estudar a utilização do _frameworks_ React.js e React-Native
* Elaborar diagrama ER
* Estudar acerca de tecnologias de autenticação via _web token_
* Aprimorar conhecimento sobre API's de localização
* Pesquisar legislação vigente a respeito de assuntos relacionados a adoção e cuidados com os animais

# Requisitos

## Requisitos Funcionais (RF)

* RF001 - Cadastrar usuário
* RF002 - Editar usuário
* RF003 - Cadastrar animal
* RF004 - Manifestar interesse em um animal cadastrado
* RF005 - Alterar característica do animal
* RF006 - Alterar status do animal (adotado para disponível)
* RF007 - Consultar lista de interessados em determinado animal (apenas usuário que cadastrou o animal)
* RF008 - Cadastrar feiras de adoção
* RF009 - Registrar denúncia
* RF010 - Possibilitar envio e recebimento de mensagens entre usuários
* RF011 - Possibilitar ao usuário fazer um _review_ do processo de adoção

## Requisitos Não Funcionais (RNF)

* RNF001 - Gerar estatísticas referentes a animais adotados
* RNF002 - Autenticar _login_ via _web token_
* RNF003 - Funcionamento exclusivamente _online_
* RNF004 - Cadastrar apenas cães e gatos entre os animais

# Cronograma

|                                                                                                 	| Mar 	| Abr 	| Mai 	| Jun 	| Jul 	| Ago 	| Set 	| Out 	| Nov 	| Dez 	|
|-------------------------------------------------------------------------------------------------	|-----	|-----	|-----	|-----	|-----	|-----	|-----	|-----	|-----	|-----	|
| Inicialização do repositório, objetivos geral e específicos, requisitos do sistema e cronograma 	|  ■  	|     	|     	|     	|     	|     	|     	|     	|     	|     	|
| Estudar o _framework_ React Native                                                              	|     	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|     	|     	|     	|     	|
| Criar diagrama ER - Banco de Dados                                                              	|     	|  ■  	|     	|     	|     	|     	|     	|     	|     	|     	|
| Elaborar fluxo de telas                                                                         	|     	|     	|  ■  	|  ■  	|     	|     	|     	|     	|     	|     	|
| Elaborar interface gráfica                                                                      	|     	|     	|     	|  ■  	|  ■  	|     	|     	|     	|     	|     	|
| Implementar CRUD de animais                                                                     	|     	|  ■  	|     	|     	|     	|     	|     	|     	|     	|     	|
| Implementar CRUD de usuários                                                                    	|     	|  ■  	|     	|     	|     	|     	|     	|     	|     	|     	|
| Implementar sistema de login autenticado                                                        	|     	|     	|  ■  	|     	|     	|     	|     	|     	|     	|     	|
| Implementar sistema de comunicação intra-usuários                                               	|     	|     	|     	|     	|     	|  ■  	|     	|     	|     	|     	|
| Implementar filtros de busca                                                                    	|     	|     	|     	|     	|     	|     	|  ■  	|     	|     	|     	|
| Implementar espaço de divulgação de eventos e feiras                                            	|     	|     	|     	|     	|     	|     	|     	|  ■  	|     	|     	|
| Implementar espaço para denúncias                                                               	|     	|     	|     	|     	|     	|     	|     	|  ■  	|     	|     	|
| Hospedar sistema em servidor em nuvem                                                           	|     	|     	|     	|     	|     	|     	|     	|     	|  ■  	|     	|
| Testar funcionalidades                                                                          	|     	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|
| Elaborar relatório                                                                              	|     	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|  ■  	|