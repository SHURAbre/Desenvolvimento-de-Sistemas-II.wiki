# TG4 – Diagrama de Sequência de Projeto e Aplicação de GRASP

### Diagrama de Sequência (Projeto)

O diagrama abaixo representa a execução do caso de uso “Criar Rotina” no nível de projeto, mostrando métodos e responsabilidades atribuídas segundo os padrões GRASP.

<img width="668" height="472" alt="image" src="https://github.com/user-attachments/assets/55dbb21a-9ad9-46a6-be68-1d4d3b5fc559" />

### Aplicação dos Padrões GRASP

Controlador

A classe ControladorRotina recebe as requisições da interface, coordena o fluxo do caso de uso e aciona os objetos adequados. Atua como ponto central do processamento.

Criador

O ControladorRotina cria instâncias de Rotina, pois recebe os dados da tela e inicia o processo de criação. Isso segue o padrão Creator.

Especialista na Informação

A classe Rotina é responsável por validar seus próprios dados, pois possui as informações necessárias para isso.

Alta Coesão

Cada classe desempenha apenas tarefas coerentes

    •  A Tela exibe informações.
    •  O Controlador coordena ações.
    •  A Rotina executa lógica de negócio.
    •  O DAO manipula dados persistentes.

Baixo Acoplamento

    •  O Controlador não acessa o banco diretamente; o DAO realiza a persistência.
    •  A Rotina não conhece a tela.
    •  A tela não conhece o DAO.
    •  As dependências são minimizadas.