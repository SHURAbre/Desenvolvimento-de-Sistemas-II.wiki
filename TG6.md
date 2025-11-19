# TG6 – Descrição da Arquitetura do Sistema

O sistema Gerenciador de Rotinas foi projetado utilizando uma arquitetura em camadas, que promove separação de responsabilidades e facilita a manutenção e evolução do sistema.

### Arquitetura em Camadas
    •    Camada de Apresentação (UI): responsável pela interação com o usuário, exibindo telas e recebendo entradas.
    •    Camada de Aplicação (Controle): responsável por coordenar as ações entre a interface e a lógica de negócio.
    •    Camada de Negócio (Serviço): implementa as regras de negócio, validando e processando as informações.
    •    Camada de Persistência (Dados): gerencia o armazenamento e recuperação de dados no banco de dados.

Essa divisão em pacotes permite que as alterações em uma camada não afetem as demais, promovendo baixo acoplamento e alta coesão no sistema.

### Diagrama:

<img width="657" height="640" alt="image" src="https://github.com/user-attachments/assets/4303ef4b-aa68-4ad3-8647-86fc20f20112" />
