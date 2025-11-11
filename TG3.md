# TG3 - Levantamento e especificação de requisitos


### Histórico de Revisões

| Versão | Data     | Descrição                                   | Autor   |
|--------|----------|---------------------------------------------|---------|
| 1.0    | 28/09/25 | Primeira minuta. A ser refinada posteriormente | Danilo |

### Introdução

Este documento é o repositório de todos os requisitos do sistema Gerenciador de Rotinas, não documentados diretamente nos casos de uso.


### Requisitos Funcionais

    •    01 – O usuário deve poder criar rotina, informando título, descrição, data e horário.

    •    02 – O usuário deve poder editar rotina previamente cadastrada.

    •    03 – O usuário deve poder excluir rotina do sistema.

    •    04 – O usuário deve poder visualizar rotina cadastrada e seus detalhes.

    •    05 – O usuário deve poder marcar rotina como concluída.

    •    06 – O sistema deve enviar notificações de lembrete sobre rotinas programadas.


### Requisitos Não Funcionais

Segurança

    •    Toda utilização requer autenticação do usuário.

    •    Mensalmente os usuários devem realizar a alteração da senha de acesso ao sistema.

    •    Para usuários administradores, a autenticação deve ser realizada utilizando duplo fator de verificação.
Usabilidade / Fatores Humanos

    •    O sistema deve ser acessível tanto em desktop quanto em dispositivos móveis.

    •    A interface deve ser simples, intuitiva e responsiva.

    •    O texto deve ser legível em diferentes tamanhos de tela.

    •    Cores associadas a formas comuns de daltonismo devem ser evitadas.

    •    Alertas importantes devem utilizar sons ou ícones de destaque, não apenas texto.


Confiabilidade

    •    Em caso de falha no envio de uma notificação, o sistema deve tentar reenviar automaticamente.

    •    Se ocorrer falha na conexão com o banco de dados, os dados devem ser armazenados temporariamente e reenviados quando a conexão for restabelecida.


Desempenho

    •    O sistema deve responder às interações do usuário em menos de 2 segundos.

    •    Notificações devem ser entregues em tempo real, com até 30 segundos de atraso máximo.


Regras de Negócio

    •    01 – Um usuário só pode visualizar e editar suas próprias rotinas.

    •    02 – Uma rotina só pode ser marcada como concluída após sua criação.

    •    03 – Cada rotina deve ter pelo menos título e data obrigatórios.

    •    04 – O sistema deve notificar o usuário 15 minutos antes do horário definido para a rotina.

    •    05 – Apenas usuários autenticados podem criar, editar ou excluir rotinas.