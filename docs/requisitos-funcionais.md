# Especificação de Requisitos Funcionais — Bloom

**Projeto:** Bloom — Beauty Booking System
**Autora:** Elisa Correia Visconde
**Versão:** 1.0
**Data:** 30/12/2026
**Status:** Aprovado

## 1. Objetivo

Este documento apresenta os requisitos funcionais do Bloom, descrevendo os comportamentos e funcionalidades que deverão ser disponibilizados pelo sistema.

Os requisitos foram definidos com base no Documento de Visão, no Documento de Stakeholders e nas decisões tomadas durante a elicitação de requisitos.

## 2. Convenção de identificação

Cada requisito funcional possui um identificador único no formato `RFXXX`, em que:

- RF: Requisito Funcional.
- XXX: Número sequencial do requisito.

Os identificadores deverão ser preservados durante a evolução do projeto para garantir a rastreabilidade entre requisitos, regras de negócio, histórias de usuário e casos de teste.

## 3. Área pública

### RF001 — Consultar catálogo de serviços

O sistema deverá permitir que visitantes e clientes consultem os serviços ativos oferecidos pelo salão, incluindo seus nomes, descrições, preços e durações estimadas, sem necessidade de autenticação.

### RF051 — Consultar informações institucionais

O sistema deverá disponibilizar uma área pública para apresentação do salão, incluindo informações institucionais, localização, canais de contato e horários de funcionamento.

## 4. Cadastro e autenticação do cliente

### RF030 — Cadastrar cliente

O sistema deverá permitir que visitantes criem uma conta de cliente utilizando seus dados pessoais, endereço de e-mail e senha.

### RF031 — Autenticar cliente

O sistema deverá permitir que clientes cadastrados realizem autenticação utilizando e-mail e senha.

### RF032 — Encerrar sessão do cliente

O sistema deverá permitir que clientes autenticados encerrem sua sessão.

### RF033 — Recuperar senha

O sistema deverá permitir que clientes solicitem a recuperação de senha por meio de um link temporário enviado ao e-mail cadastrado.

### RF034 — Consultar perfil

O sistema deverá permitir que clientes autenticados consultem seus próprios dados cadastrais.

### RF035 — Editar perfil

O sistema deverá permitir que clientes autenticados atualizem seus dados cadastrais, respeitando as restrições de validação e segurança.

### RF040 — Ativar conta

O sistema deverá permitir que clientes cadastrados pelo administrador ativem suas contas e definam suas senhas por meio de um link de ativação.

## 5. Agendamento de serviços

### RF002 — Consultar profissionais disponíveis

O sistema deverá apresentar os profissionais habilitados e disponíveis para executar os serviços selecionados, considerando a data, o horário e a viabilidade da combinação de atendimentos.

### RF003 — Selecionar profissionais

O sistema deverá permitir que o cliente escolha manualmente um profissional ou solicite sua atribuição automática para cada serviço, após selecionar a data e o horário do agendamento.

### RF004 — Atribuir profissionais automaticamente

O sistema deverá atribuir automaticamente profissionais habilitados e disponíveis, priorizando a menor duração total do agendamento e, entre alternativas equivalentes, os profissionais com menor quantidade de atendimentos no dia.

Em caso de empate, deverá ser considerada a ordem de cadastro dos profissionais.

### RF005 — Consultar disponibilidade de horários

O sistema deverá apresentar datas e horários nos quais seja possível realizar todos os serviços selecionados, considerando:

- Duração dos serviços.
- Horário de funcionamento do salão.
- Disponibilidade dos profissionais.
- Habilitações profissionais.
- Agendamentos existentes.
- Bloqueios de horários.
- Compatibilidade entre serviços.
- Possibilidade de execução consecutiva ou simultânea.

### RF006 — Solicitar agendamento

O sistema deverá permitir que clientes autenticados solicitem o agendamento de um ou mais serviços em uma única reserva.

Os agendamentos solicitados pelo cliente deverão ser registrados inicialmente com status pendente.

### RF007 — Consultar status do agendamento

O sistema deverá permitir que clientes autenticados consultem o status de seus próprios agendamentos.

### RF008 — Cancelar agendamento

O sistema deverá permitir que clientes autenticados cancelem seus agendamentos pendentes ou confirmados, respeitando o prazo mínimo de duas horas antes do início do atendimento.

### RF009 — Reagendar atendimento

O sistema deverá permitir que clientes autenticados alterem a data e o horário de seus agendamentos pendentes ou confirmados, respeitando o prazo mínimo de duas horas antes do início do atendimento.

O reagendamento deverá preservar o status anterior e, quando aplicável, o prazo original de expiração.

Caso o novo horário esteja indisponível, o agendamento original deverá ser preservado.

### RF036 — Consultar histórico de serviços

O sistema deverá permitir que clientes consultem o histórico de seus atendimentos concluídos, apresentando as informações dos serviços realizados sem exibir seus valores monetários.

### RF037 — Consultar próximos agendamentos

O sistema deverá permitir que clientes consultem seus agendamentos futuros pendentes e confirmados.

### RF038 — Consultar resumo do agendamento

O sistema deverá apresentar um resumo antes da confirmação da solicitação, contendo:

- Serviços selecionados.
- Profissionais atribuídos.
- Data do atendimento.
- Horários de início e término.
- Duração total estimada.
- Valor total dos serviços.

### RF048 — Consultar programação individual dos serviços

O sistema deverá apresentar os horários de início e término e o profissional responsável por cada serviço pertencente ao agendamento.

### RF049 — Recalcular programação do agendamento

O sistema deverá recalcular a programação dos serviços quando o cliente alterar suas seleções ou preferências durante a criação do agendamento.

### RF050 — Informar indisponibilidade de combinação

O sistema deverá informar ao cliente quando não existir uma combinação viável de serviços, profissionais e horários que respeite as restrições estabelecidas.

## 6. Agendamento inteligente

### RF045 — Organizar serviços automaticamente

O sistema deverá organizar os serviços selecionados de maneira a minimizar a duração total do atendimento, respeitando a ordem de seleção, as preferências do cliente e as restrições operacionais.

A organização deverá permitir a execução simultânea de serviços compatíveis e utilizar a execução consecutiva, sem intervalos, quando a simultaneidade não for possível.

### RF046 — Calcular duração efetiva do agendamento

O sistema deverá calcular a duração efetiva do agendamento considerando o intervalo entre o início do primeiro serviço e o término do último serviço.

O cálculo deverá considerar a eventual sobreposição de serviços compatíveis.

### RF041 — Expirar agendamentos pendentes

O sistema deverá expirar automaticamente os agendamentos pendentes que não forem aprovados dentro do prazo de duas horas corridas.

Para solicitações realizadas durante o expediente administrativo, a contagem deverá iniciar no momento da criação do agendamento.

Para solicitações realizadas fora do expediente administrativo, a contagem deverá iniciar no próximo horário de abertura administrativa.

Caso o horário previsto para o início do atendimento seja atingido antes do término do prazo de aprovação, o agendamento deverá expirar imediatamente.

Os horários reservados deverão permanecer bloqueados enquanto o agendamento estiver pendente e deverão ser liberados após sua expiração.

## 7. Autenticação administrativa

### RF010 — Autenticar administrador

O sistema deverá permitir que administradores autorizados realizem autenticação para acessar a área administrativa.

### RF011 — Encerrar sessão administrativa

O sistema deverá permitir que administradores autenticados encerrem sua sessão.

## 8. Gerenciamento administrativo de agendamentos

### RF012 — Consultar agenda

O sistema deverá permitir que o administrador consulte a agenda do salão, incluindo datas, horários, clientes, serviços, profissionais e status dos agendamentos.

### RF013 — Consultar solicitações pendentes

O sistema deverá permitir que o administrador consulte as solicitações de agendamento que aguardam aprovação.

### RF014 — Aprovar agendamento

O sistema deverá permitir que o administrador aprove solicitações pendentes válidas, alterando seu status para confirmado.

### RF015 — Recusar agendamento

O sistema deverá permitir que o administrador recuse solicitações pendentes, alterando seu status para recusado e liberando os horários reservados.

### RF016 — Registrar agendamento administrativo

O sistema deverá permitir que o administrador registre agendamentos solicitados presencialmente ou por telefone.

Esses agendamentos deverão ser confirmados imediatamente, desde que respeitem as regras de disponibilidade e compatibilidade.

### RF017 — Editar agendamento

O sistema deverá permitir que o administrador altere informações de agendamentos existentes, respeitando as restrições de disponibilidade, compatibilidade e integridade dos dados.

### RF018 — Cancelar agendamento administrativamente

O sistema deverá permitir que o administrador cancele agendamentos pendentes ou confirmados, liberando os horários reservados.

### RF019 — Atualizar status do atendimento

O sistema deverá permitir que o administrador atualize o status dos agendamentos de acordo com as transições válidas do ciclo de vida do atendimento.

## 9. Gerenciamento de serviços

### RF020 — Cadastrar serviço

O sistema deverá permitir que o administrador cadastre serviços, informando nome, descrição, preço e duração estimada.

### RF021 — Editar serviço

O sistema deverá permitir que o administrador atualize as informações dos serviços cadastrados.

### RF022 — Desativar serviço

O sistema deverá permitir que o administrador desative serviços, impedindo sua seleção em novos agendamentos e preservando os registros históricos.

### RF044 — Configurar compatibilidade entre serviços

O sistema deverá permitir que o administrador configure quais serviços podem ser executados simultaneamente em um mesmo atendimento.

## 10. Gerenciamento de profissionais

### RF023 — Cadastrar profissional

O sistema deverá permitir que o administrador cadastre profissionais responsáveis pela execução dos serviços.

### RF024 — Editar profissional

O sistema deverá permitir que o administrador atualize as informações dos profissionais cadastrados.

### RF025 — Desativar profissional

O sistema deverá permitir que o administrador desative profissionais, impedindo sua atribuição em novos agendamentos e preservando os registros históricos.

### RF026 — Associar profissionais a serviços

O sistema deverá permitir que o administrador associe profissionais aos serviços para os quais possuem habilitação.

## 11. Gerenciamento de disponibilidade

### RF027 — Configurar horário de funcionamento

O sistema deverá permitir que o administrador configure os dias e horários de funcionamento do salão.

### RF028 — Configurar disponibilidade profissional

O sistema deverá permitir que o administrador configure os dias e horários de disponibilidade de cada profissional.

### RF029 — Bloquear horários

O sistema deverá permitir que o administrador registre bloqueios de horários relacionados ao salão ou a profissionais específicos, impedindo novos agendamentos nesses períodos.

### RF052 — Configurar expediente administrativo

O sistema deverá permitir que o administrador configure os dias e horários de funcionamento do expediente administrativo, independentemente dos horários de funcionamento do salão.

O expediente administrativo deverá ser utilizado como referência para determinar o início da contagem do prazo de aprovação das solicitações de agendamento.

## 12. Gerenciamento administrativo de clientes

### RF039 — Cadastrar cliente administrativamente

O sistema deverá permitir que o administrador cadastre clientes que solicitem atendimentos presencialmente ou por telefone, sem exigir que possuam uma conta previamente ativada.

### RF042 — Consultar clientes cadastrados

O sistema deverá permitir que o administrador consulte os dados dos clientes cadastrados.

### RF043 — Consultar histórico de clientes

O sistema deverá permitir que o administrador consulte o histórico de atendimentos de clientes cadastrados.

### RF047 — Enviar link de ativação

O sistema deverá enviar um link de ativação ao e-mail informado durante o cadastro administrativo, permitindo que o cliente defina sua senha e ative sua conta.

## 13. Histórico de versões

| Versão | Data       | Autora        | Descrição                                                 |
| ------ | ---------- | ------------- | --------------------------------------------------------- |
| 1.0    | 30/12/2026 | Elisa Correia Visconde | Especificação inicial dos requisitos funcionais do Bloom. |
