# TG2 – Modelagem de Negócio e Prototipação

### Modelo de Domínio:

A modelagem de domínio foi realizada a partir dos casos de uso identificados no TG1 e foram definidos os elementos centrais do sistema: Usuário, Rotina, Tarefa e Notificação.
Segue a análise:

    • O Usuário pode possuir várias rotinas;
    • Cada Rotina pode ter várias Tarefas;
    • As Notificações estão vinculadas às rotinas, pois lembram o usuário sobre prazos;


### Diagrama:

<img width="221" height="679" alt="image" src="https://github.com/user-attachments/assets/a97838b9-d777-4938-b09f-c1bb39b33e24" />



### Como a modelagem foi realizada:

A modelagem foi construída tomando como base os casos de uso definidos no TG1.

    • Os atores e suas ações ajudaram a identificar as entidades principais (Usuário, Rotina, Tarefa e Notificação);
    • Os relacionamentos foram definidos a partir das interações descritas nos fluxos;
    • O usuário cria e gerencia rotinas;
    • Uma rotina contém tarefas;
    • O sistema envia notificações associadas às rotinas;
    • Não foram utilizados padrões externos de análise, apenas a derivação direta dos casos de uso;


### Prototipação:

Com base nas interações do sistema, foram elaboradas telas em baixa fidelidade (wireframes) utilizando o Figma.

As principais telas são:
    
Tela de Login

    • Entrada de e-mail e senha, botão “Entrar” e link “Esqueci minha senha”;
<img width="777" height="830" alt="Login-TG2" src="https://github.com/user-attachments/assets/dccdcc27-04c7-46af-90e0-7d20d8c6e085" />


Tela Principal (Lista de Rotinas)

    • Exibe as rotinas cadastradas;
    • Botões para criar, editar e excluir rotinas;
    • Ícone de notificações;
![Rotina-TG2](https://github.com/user-attachments/assets/09d81819-6ac3-43d2-b142-d50bc0ff2903)


Tela Criar/Editar Rotina

    • Formulário com campos de título, descrição, data e hora;
    • Botão “Salvar”;
<img width="1152" height="775" alt="Formulario-TG2" src="https://github.com/user-attachments/assets/1c770ea6-1df3-425a-8e73-2ac77feecd1c" />

Tela Detalhes da Rotina 

    • Mostra informações da rotina;
    • Lista de tarefas vinculadas;
    • Opção para marcar tarefa como concluída;
<img width="762" height="778" alt="Agenda-TG2" src="https://github.com/user-attachments/assets/3f777117-ea64-495b-86ff-d10d5a5d6e0e" />

Tela de Notificações

    • Exibe notificações pendentes e já visualizadas;
<img width="1002" height="840" alt="Notificacao-TG2" src="https://github.com/user-attachments/assets/1e1e4f17-80c4-45f9-8e86-ae2646ac819d" />