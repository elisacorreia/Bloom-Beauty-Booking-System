# Documento de Stakeholders — Bloom

**Projeto:** Bloom — Beauty Booking System  
**Autora:** Elisa Correia Visconde 
**Versão:** 1.1
**Data:** 30/12/2026
**Status:** Aprovado

## 1. Objetivo

Este documento tem como objetivo identificar e caracterizar os stakeholders do Bloom, considerando suas necessidades, expectativas, responsabilidades, interesses e níveis de influência sobre o desenvolvimento e a utilização do sistema.

A identificação dos stakeholders servirá como referência para a elicitação, especificação, priorização e validação dos requisitos.

## 2. Identificação dos stakeholders

| ID | Stakeholder | Classificação | Interação com o sistema |
|---|---|---|---|
| ST001 | Cliente | Externo | Direta |
| ST002 | Administrador | Interno | Direta |
| ST003 | Profissional | Interno | Indireta |
| ST004 | Desenvolvedora | Equipe do projeto | Técnica |

## 3. Caracterização dos stakeholders

### 3.1. ST001 — Cliente

**Descrição:** Pessoa interessada em contratar e realizar os serviços oferecidos pelo salão de beleza.

**Responsabilidades:**

- Fornecer informações válidas durante o cadastro.
- Manter seus dados pessoais atualizados.
- Selecionar os serviços desejados.
- Comparecer aos atendimentos confirmados.
- Respeitar as regras de cancelamento e reagendamento.

**Necessidades:**

- Consultar os serviços disponíveis.
- Conhecer preços e duração dos procedimentos.
- Encontrar datas e horários disponíveis.
- Escolher profissionais de sua preferência.
- Agendar múltiplos serviços.
- Acompanhar o status dos agendamentos.
- Cancelar ou reagendar atendimentos.
- Consultar seu histórico de serviços realizados.


**Expectativas:**

- Interface intuitiva e responsiva.
- Rapidez no processo de agendamento.
- Segurança e privacidade dos dados pessoais.
- Redução do tempo de permanência no salão.
- Informações claras e atualizadas.

**Nível de interesse:** Alto.

**Nível de influência:** Médio.

### 3.2. ST002 — Administrador

**Descrição:** Pessoa responsável pelo gerenciamento das atividades, informações e atendimentos do estabelecimento.

**Responsabilidades:**

- Gerenciar os agendamentos.
- Aprovar ou recusar solicitações.
- Manter atualizados os serviços oferecidos.
- Gerenciar os profissionais cadastrados.
- Configurar expedientes e disponibilidades.
- Definir a compatibilidade entre serviços.
- Registrar agendamentos presenciais e telefônicos.
- Atualizar o status dos atendimentos.
- Configurar e manter atualizado o expediente administrativo.

**Necessidades:**

- Visualizar a agenda de maneira centralizada.
- Controlar solicitações pendentes.
- Identificar horários disponíveis.
- Evitar conflitos de agendamentos.
- Gerenciar clientes, profissionais e serviços.
- Configurar restrições de atendimento.
- Consultar informações sobre os atendimentos realizados.
- Configurar o expediente administrativo independentemente dos horários de funcionamento do salão.

**Expectativas:**

- Redução do trabalho administrativo manual.
- Maior controle sobre a agenda.
- Organização eficiente dos atendimentos.
- Confiabilidade das informações.
- Facilidade de utilização e configuração.

**Nível de interesse:** Alto.

**Nível de influência:** Alto.

### 3.3. ST003 — Profissional

**Descrição:** Pessoa responsável pela execução dos serviços de beleza oferecidos pelo estabelecimento.

Embora seja impactado diretamente pelas decisões do sistema, o profissional não possuirá acesso autenticado na versão inicial do Bloom.

**Responsabilidades:**

- Executar os serviços para os quais possui habilitação.
- Cumprir os horários dos atendimentos.
- Informar ao administrador alterações em sua disponibilidade.
- Comunicar restrições relacionadas à execução simultânea de procedimentos.

**Necessidades:**

- Possuir uma agenda organizada.
- Evitar conflitos entre atendimentos.
- Receber serviços compatíveis com suas habilitações.
- Ter sua disponibilidade respeitada.
- Possuir uma distribuição adequada de atendimentos.

**Expectativas:**

- Redução de conflitos de horários.
- Organização eficiente da rotina de trabalho.
- Respeito aos períodos de indisponibilidade.
- Distribuição equilibrada dos atendimentos, quando compatível com a otimização da duração total.

**Nível de interesse:** Alto.

**Nível de influência:** Médio.

### 3.4. ST004 — Desenvolvedora

**Descrição:** Pessoa responsável pela concepção, documentação, implementação, validação e manutenção do Bloom.

**Responsabilidades:**

- Realizar a Engenharia de Requisitos.
- Documentar as decisões do projeto.
- Projetar a arquitetura do sistema.
- Desenvolver as interfaces.
- Implementar as regras de negócio.
- Modelar o banco de dados.
- Desenvolver e executar testes.
- Garantir a segurança e a integridade das informações.
- Gerenciar o versionamento do projeto.

**Necessidades:**

- Requisitos claros, consistentes e rastreáveis.
- Escopo definido e controlado.
- Arquitetura organizada.
- Código manutenível.
- Critérios de aceitação verificáveis.
- Documentação atualizada.

**Expectativas:**

- Desenvolvimento incremental do produto.
- Redução de retrabalho.
- Qualidade técnica da implementação.
- Aplicação de boas práticas de Engenharia de Software.
- Construção de um projeto completo para portfólio profissional.

**Nível de interesse:** Alto.

**Nível de influência:** Alto.

## 4. Matriz de interesse e influência

| ID | Stakeholder | Interesse | Influência | Estratégia de gerenciamento |
|---|---|---|---|---|
| ST001 | Cliente | Alto | Médio | Consultar e manter informado. |
| ST002 | Administrador | Alto | Alto | Gerenciar de perto e validar decisões de negócio. |
| ST003 | Profissional | Alto | Médio | Consultar sobre disponibilidade e restrições operacionais. |
| ST004 | Desenvolvedora | Alto | Alto | Participar continuamente das decisões técnicas e do desenvolvimento. |

## 5. Necessidades dos stakeholders

| ID | Stakeholder | Necessidade |
|---|---|---|
| NE001 | ST001 | Consultar informações sobre os serviços oferecidos. |
| NE002 | ST001 | Realizar agendamentos de maneira autônoma. |
| NE003 | ST001 | Reduzir a duração total dos atendimentos. |
| NE004 | ST001 | Escolher profissionais de sua preferência. |
| NE005 | ST001 | Gerenciar seus próprios agendamentos. |
| NE006 | ST001 | Consultar seu histórico de serviços. |
| NE007 | ST001 | Ter seus dados pessoais protegidos. |
| NE008 | ST002 | Centralizar o gerenciamento dos atendimentos. |
| NE009 | ST002 | Controlar a aprovação das solicitações. |
| NE010 | ST002 | Gerenciar serviços, profissionais e clientes. |
| NE011 | ST002 | Configurar disponibilidades e restrições. |
| NE012 | ST002 | Evitar conflitos e inconsistências na agenda. |
| NE013 | ST002 | Registrar atendimentos solicitados por diferentes canais. |
| NE014 | ST003 | Ter sua disponibilidade respeitada. |
| NE015 | ST003 | Executar serviços compatíveis com suas habilitações. |
| NE016 | ST003 | Possuir uma distribuição adequada de atendimentos. |
| NE017 | ST004 | Possuir requisitos documentados e rastreáveis. |
| NE018 | ST004 | Garantir a qualidade técnica e a manutenibilidade do sistema. |
| NE019 | ST004 | Controlar a evolução do escopo do produto. |
| NE020 | ST002 | Configurar o expediente administrativo para adequar o início do prazo de aprovação das solicitações. |

## 6. Atores do sistema

| ID | Ator | Descrição |
|---|---|---|
| AT001 | Visitante | Usuário não autenticado que consulta informações públicas e pode iniciar o processo de agendamento. |
| AT002 | Cliente | Usuário autenticado que gerencia sua conta e seus agendamentos. |
| AT003 | Administrador | Usuário autenticado com permissões administrativas. |

Os profissionais não serão considerados atores na versão inicial, pois não interagirão diretamente com o sistema.

A desenvolvedora também não será considerada um ator das funcionalidades de negócio, uma vez que sua atuação está relacionada ao desenvolvimento e à manutenção do produto.

## 7. Estratégia de comunicação e validação

| Stakeholder | Estratégia | Momento |
|---|---|---|
| Cliente | Entrevistas, questionários e testes de usabilidade. | Elicitação, prototipação e validação. |
| Administrador | Entrevistas, revisão de requisitos e demonstrações. | Elicitação, especificação e entregas incrementais. |
| Profissional | Entrevistas e análise das restrições operacionais. | Definição das regras de negócio. |
| Desenvolvedora | Revisão documental, análise técnica e testes. | Durante todo o ciclo de desenvolvimento. |

## 8. Histórico de versões

| Versão | Data | Autora | Descrição |
|---|---|---|---|
| 1.0 | 30/12/2026 | Elisa Correia Visconde | Identificação e caracterização inicial dos stakeholders do Bloom. |
| 1.1 | 30/12/2026 | Elisa Correia Visconde | Inclusão da necessidade e responsabilidade relacionadas à configuração do expediente administrativo. |