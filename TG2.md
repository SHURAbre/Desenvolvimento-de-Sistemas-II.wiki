TG2 – Modelagem de Negócio e Prototipação

Modelo de Domínio:

A modelagem de domínio foi realizada a partir dos casos de uso identificados no TG1 e foram definidos os elementos centrais do sistema: Usuário, Rotina, Tarefa e Notificação.
Segue a análise:

    • O Usuário pode possuir várias rotinas;
    • Cada Rotina pode ter várias Tarefas;
    • As Notificações estão vinculadas às rotinas, pois lembram o usuário sobre prazos;


Diagrama:

<img width="777" height="830" alt="Login-TG2" src="https://github.com/user-attachments/assets/b323146f-8b6e-4373-8ee6-69ea5f78d172" />



Como a modelagem foi realizada:

A modelagem foi construída tomando como base os casos de uso definidos no TG1.

    • Os atores e suas ações ajudaram a identificar as entidades principais (Usuário, Rotina, Tarefa e Notificação);
    • Os relacionamentos foram definidos a partir das interações descritas nos fluxos;
    • O usuário cria e gerencia rotinas;
    • Uma rotina contém tarefas;
    • O sistema envia notificações associadas às rotinas;
    • Não foram utilizados padrões externos de análise, apenas a derivação direta dos casos de uso;


Prototipação:

Com base nas interações do sistema, foram elaboradas telas em baixa fidelidade (wireframes) utilizando o Figma.

As principais telas são:
    
Tela de Login

    • Entrada de e-mail e senha, botão “Entrar” e link “Esqueci minha senha”;
!"C:\Users\recup\OneDrive\Área de Trabalho\Mackenzie\DS2\Login-TG2.png"

Tela Principal (Lista de Rotinas)

    • Exibe as rotinas cadastradas;
    • Botões para criar, editar e excluir rotinas;
    • Ícone de notificações;
***cole a imagem aq***

Tela Criar/Editar Rotina

    • Formulário com campos de título, descrição, data e hora;
    • Botão “Salvar”;
***cole a imagem aq***

Tela Detalhes da Rotina 

    • Mostra informações da rotina;
    • Lista de tarefas vinculadas;
    • Opção para marcar tarefa como concluída;
***cole a imagem aq***

Tela de Notificações

    • Exibe notificações pendentes e já visualizadas;
***cole a imagem aq***