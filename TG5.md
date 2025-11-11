# TG5 - Modularização (Diagrama de Componentes)

### Visão Geral do Sistema

O sistema Gerenciador de Rotinas foi modularizado em componentes para facilitar a manutenção, a escalabilidade e a reutilização do código.
Cada componente representa uma parte lógica do sistema, responsável por um conjunto de funcionalidades específicas.
A seguir é apresentada a visão de alto nível dos componentes e suas interações.

### Diagrama:

<img width="588" height="413" alt="image" src="https://github.com/user-attachments/assets/706a423c-b243-41f0-8457-1efe56a012e5" />

### Descrição dos Componentes

Interface Usuário
- Responsável pela interação com o usuário. Permite o cadastro, edição, exclusão e visualização das rotinas e tarefas. Envia comandos ao módulo de controle e recebe respostas formatadas.

Módulo de Controle de Rotinas
- Componente principal que centraliza a lógica de negócio do sistema.
- Gerencia as operações de criação, edição, exclusão e marcação de tarefas concluídas. Também coordena a comunicação entre a interface e os demais módulos.

Módulo de Notificações
- Gerencia o envio de notificações automáticas para lembrar o usuário de suas tarefas.
- Depende do Serviço de Agendamento de Notificações para programar os lembretes no horário definido.

Módulo de Persistência de Dados
- Responsável pelo armazenamento e recuperação das informações no banco de dados.
Fornece serviços para gravar, atualizar, excluir e consultar rotinas e notificações.

Serviço de Agendamento de Notificações
- Componente auxiliar que agenda as notificações e verifica o horário de envio.
- É acessado pelo Módulo de Notificações.

Banco de Dados
- Repositório onde ficam armazenadas as informações das rotinas, usuários e notificações.

Justificativa das Conexões:

    • A Interface Usuário se conecta ao Módulo de Controle de Rotinas porque este é o intermediário entre o usuário e a lógica de negócio.
    • O Módulo de Controle de Rotinas se comunica com o Módulo de Notificações para gerar lembretes e com o Módulo de Persistência de Dados para salvar e consultar informações.
    • O Módulo de Persistência de Dados acessa diretamente o Banco de Dados para manipular os registros.
    • O Módulo de Notificações depende do Serviço de Agendamento para realizar o envio automático das notificações.