# TG4 - Modelos de interação com aplicação de padrões GRASP

### Diagrama do Caso de Uso Principal do Sistema:

<img width="943" height="414" alt="image" src="https://github.com/user-attachments/assets/6cd187bd-63c8-4f24-8cdb-6200361dc146" />

### Aplicação dos Padrões GRASP

Controlador

- Aplicação: A classe ControladorDeRotinas atua como ponto central de controle das requisições feitas pelo usuário, intermediando a comunicação entre a interface e o serviço.
- Motivo: Foi aplicada a responsabilidade de orquestrar o fluxo de criação de rotina, seguindo o padrão Controller, que define um objeto responsável por receber e coordenar requisições do sistema.

Criador

- Aplicação: O ServicoDeRotinas é responsável por criar instâncias da entidade Rotina, pois ele possui as informações necessárias para realizar essa operação.
- Motivo: O padrão Creator foi aplicado para garantir que o objeto mais apto à criação de outro seja o responsável por fazê-lo, mantendo o encapsulamento e a coesão.

Especialista

- Aplicação: O ServicoDeRotinas é quem realiza as validações e o processamento dos dados da rotina, pois possui o conhecimento necessário sobre as regras de negócio.
- Motivo: O padrão Information Expert (Especialista) foi aplicado, atribuindo a responsabilidade ao objeto que detém as informações para executar a tarefa.

Alta Coesão

- Aplicação: Cada classe possui responsabilidades bem definidas: a tela apenas exibe e coleta informações, o controlador coordena ações e o serviço executa a lógica de negócio.
- Motivo: O padrão High Cohesion foi aplicado para manter o foco e a clareza de propósito em cada componente, reduzindo sobrecarga de responsabilidades.

Baixo Acoplamento

- Aplicação: As classes se comunicam através de interfaces bem definidas, sem depender diretamente das implementações internas umas das outras.
- Motivo: O padrão Low Coupling foi aplicado para facilitar a manutenção, reuso e testabilidade do sistema.