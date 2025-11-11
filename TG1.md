# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

### Cenário de Negócio / Concepção

Problema ou oportunidade percebida:

Muitas pessoas têm dificuldade em organizar suas rotinas diárias, o que resulta em perda de prazos, baixa produtividade e acúmulo de tarefas. A falta de um sistema simples e centralizado para auxiliar na gestão de atividades é um problema recorrente.


### Razão ou justificativa para esta demanda:

Um sistema de gerenciamento de rotinas pode ajudar os usuários a planejar suas atividades, definir prioridades e acompanhar seu progresso. Isso contribui para maior produtividade, redução de esquecimentos e melhor aproveitamento do tempo.


### Descrição sucinta do produto de software:

Será desenvolvido um sistema de gerenciamento de rotinas que permitirá ao usuário cadastrar, editar, excluir e visualizar rotinas, além de marcar tarefas como concluídas e receber notificações de lembrete.


Clientes, usuários e demais envolvidos/impactados:

    • Clientes: instituições de ensino, empresas ou indivíduos interessados em melhorar sua organização.

    • Usuários: estudantes, profissionais e qualquer pessoa que deseje organizar suas atividades.

    • Envolvidos: desenvolvedores, equipe de manutenção e suporte técnico.


### Principais critérios de qualidade para o produto:

    • Usabilidade: interface simples e intuitiva.

    • Confiabilidade: funcionamento estável, com baixo risco de falhas.

    • Portabilidade: acesso em diferentes dispositivos (desktop e mobile).

    • Desempenho: respostas rápidas às ações do usuário.

    • Segurança: proteção dos dados pessoais e rotinas cadastradas.


### Modelo de Caso de Uso

Identificação dos casos de uso por ator:

Ator principal: Usuário

    • Criar rotina

    • Editar rotina

    • Excluir rotina

    • Visualizar rotina

    • Marcar tarefa como concluída

    • Receber notificação


### Casos de uso resumidos:

    • Criar rotina: o usuário cadastra uma nova rotina preenchendo informações como título, descrição, data e horário.

    • Editar rotina: o usuário pode alterar informações de uma rotina já existente.

    • Visualizar rotina: o usuário pode acessar e consultar as rotinas cadastradas, verificando seus detalhes.

    • Marcar tarefa como concluída: o usuário pode sinalizar que uma rotina foi finalizada.

    • Receber notificação: o sistema envia lembretes automáticos sobre rotinas próximas ao horário definido.


### Caso de uso completo (crítico)

Caso de uso: Criar rotina

    • Ator principal: Usuário

    • Objetivo: Permitir que o usuário cadastre uma nova rotina.

    • Pré-condições: O usuário deve estar autenticado no sistema.

    • Pós-condições: A nova rotina estará disponível para visualização e edição.


### Fluxo principal
    
O usuário seleciona a opção “Criar rotina”.
O sistema exibe um formulário de cadastro.
O usuário preenche os campos obrigatórios (título, descrição, data e horário).
O usuário confirma a criação.
O sistema valida os dados e salva a rotina.
O sistema confirma a criação com sucesso.

### Fluxos de exceção:

    •    3a. Caso algum campo obrigatório não seja preenchido, o sistema exibe mensagem de erro e solicita correção.

    •    5a. Caso haja falha no salvamento, o sistema exibe mensagem de erro e orienta tentar novamente.

### Diagrama:

<img width="354" height="401" alt="image" src="https://github.com/user-attachments/assets/f6163ccc-2ef5-4eba-99e4-5fb34bd2e313" />
