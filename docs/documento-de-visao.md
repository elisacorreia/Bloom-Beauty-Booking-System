# Documento de Visão — Bloom

**Projeto:** Bloom — Beauty Booking System  
**Autora:** Elisa Correia Visconde
**Versão:** 1.1  
**Data:** 30/12/2026  
**Status:** Aprovado

## 1. Introdução

### 1.1. Propósito

Este documento apresenta a visão geral do Bloom — Beauty Booking System, estabelecendo seus objetivos, contexto, escopo, stakeholders, funcionalidades de alto nível, restrições e características esperadas.

O documento servirá como referência para as etapas de especificação de requisitos, modelagem, prototipação, desenvolvimento e validação do sistema.

### 1.2. Visão do produto

O Bloom é um sistema web de gerenciamento e agendamento de serviços para salões de beleza, desenvolvido com o objetivo de simplificar a marcação de atendimentos, otimizar a distribuição dos profissionais e proporcionar uma experiência intuitiva e personalizada aos clientes.

O sistema centralizará as informações relacionadas aos serviços, profissionais, clientes e agendamentos, permitindo que o estabelecimento gerencie suas atividades por meio de uma plataforma digital.

Seu principal diferencial será a organização inteligente de múltiplos serviços em um mesmo agendamento, considerando a disponibilidade dos profissionais e a possibilidade de execução simultânea de serviços compatíveis.

## 2. Contexto e problema

### 2.1. Contextualização

Salões de beleza podem utilizar aplicativos de mensagens, ligações telefônicas e agendas manuais para organizar seus atendimentos. A utilização de diferentes canais, sem uma ferramenta centralizada, pode dificultar o gerenciamento dos horários e a distribuição dos serviços entre os profissionais.

Além disso, clientes interessados em realizar múltiplos procedimentos podem enfrentar dificuldades para encontrar horários compatíveis e organizar seus atendimentos de maneira eficiente.

### 2.2. Declaração do problema

| Aspecto | Descrição |
|---|---|
| Problema | Ausência de uma plataforma centralizada para organização e agendamento dos serviços do salão. |
| Afeta | Clientes, administradores e profissionais do estabelecimento. |
| Impacto | Possíveis conflitos de horários, dificuldades de comunicação, períodos ociosos e sobrecarga administrativa. |
| Solução proposta | Sistema web de agendamento e gerenciamento integrado, com organização inteligente dos atendimentos. |

## 3. Posicionamento do produto

| Aspecto | Descrição |
|---|---|
| Para | Salões de beleza que desejam digitalizar seus processos de agendamento. |
| Que necessitam | Organizar atendimentos, gerenciar profissionais e facilitar a marcação de serviços. |
| O produto | Bloom — Beauty Booking System. |
| É um | Sistema web de gerenciamento e agendamento de serviços de beleza. |
| Que oferece | Agendamento online, gestão administrativa e organização inteligente de múltiplos serviços. |
| Diferencial | Otimização da duração dos atendimentos mediante a execução simultânea de serviços compatíveis e a distribuição automatizada dos profissionais. |

## 4. Objetivos

### 4.1. Objetivo geral

Desenvolver um sistema web que permita o gerenciamento integrado dos agendamentos de um salão de beleza, proporcionando maior eficiência operacional e uma experiência de utilização intuitiva, acessível e personalizada.

### 4.2. Objetivos específicos

- Digitalizar o processo de agendamento de serviços.
- Centralizar informações de clientes, profissionais e serviços.
- Facilitar a consulta de datas e horários disponíveis.
- Prevenir conflitos entre agendamentos.
- Permitir a realização de múltiplos serviços em um único agendamento.
- Otimizar a duração dos atendimentos por meio da execução simultânea de serviços compatíveis.
- Distribuir automaticamente os atendimentos entre profissionais disponíveis.
- Possibilitar o acompanhamento, cancelamento e reagendamento de atendimentos.
- Disponibilizar um histórico de serviços realizados aos clientes.
- Facilitar o gerenciamento administrativo do estabelecimento.
- Proporcionar uma interface responsiva, acessível e visualmente consistente.

## 5. Stakeholders

| Stakeholder | Descrição | Interesse |
|---|---|---|
| Cliente | Pessoa que utiliza os serviços do salão. | Agendar serviços, acompanhar solicitações e consultar seu histórico. |
| Administrador | Responsável pelo gerenciamento do estabelecimento. | Organizar a agenda, controlar solicitações e gerenciar serviços, profissionais e clientes. |
| Profissional | Responsável pela execução dos serviços oferecidos. | Possuir uma agenda organizada, sem conflitos e com distribuição adequada dos atendimentos. |
| Desenvolvedora | Responsável pela concepção, implementação e manutenção do sistema. | Garantir a qualidade, segurança, funcionalidade e evolução do produto. |

### 5.1. Atores do sistema

O Bloom possuirá dois atores principais:

- **Cliente:** responsável pela interação com o catálogo, gerenciamento de sua conta e solicitação de agendamentos.
- **Administrador:** responsável pelo gerenciamento das informações e operações do estabelecimento.

Os profissionais serão stakeholders do sistema, mas não possuirão acesso autenticado na versão inicial.

## 6. Escopo do produto

### 6.1. Área pública

A área pública permitirá que visitantes conheçam o estabelecimento e consultem os serviços oferecidos sem necessidade de autenticação.

Suas principais funcionalidades serão:

- Apresentação do estabelecimento.
- Consulta ao catálogo de serviços.
- Visualização de preços, descrições e duração estimada dos serviços.
- Consulta de disponibilidade para agendamento.
- Acesso às funcionalidades de cadastro e autenticação.

### 6.2. Área do cliente

A área do cliente permitirá o gerenciamento individual dos atendimentos e das informações pessoais.

Suas principais funcionalidades serão:

- Cadastro e autenticação por e-mail e senha.
- Recuperação de senha.
- Consulta e edição do perfil.
- Solicitação de agendamentos.
- Seleção de múltiplos serviços.
- Seleção de data e horário.
- Escolha manual ou automática dos profissionais por serviço.
- Consulta do cronograma e valor total do agendamento.
- Acompanhamento do status das solicitações.
- Cancelamento e reagendamento de atendimentos.
- Consulta dos próximos atendimentos.
- Consulta do histórico de serviços realizados, sem apresentação dos valores.

### 6.3. Área administrativa

A área administrativa permitirá o gerenciamento das atividades do salão.

Suas principais funcionalidades serão:

- Autenticação administrativa.
- Visualização e gerenciamento da agenda.
- Aprovação e recusa de solicitações.
- Registro de agendamentos presenciais e telefônicos.
- Edição e cancelamento de agendamentos.
- Atualização do status dos atendimentos.
- Cadastro e gerenciamento de clientes.
- Cadastro e gerenciamento de profissionais.
- Cadastro e gerenciamento de serviços.
- Associação de serviços aos profissionais habilitados.
- Configuração do expediente do estabelecimento.
- Configuração da disponibilidade dos profissionais.
- Configuração dos dias e horários do expediente administrativo, independentemente do horário de funcionamento do salão.
- Bloqueio de horários indisponíveis.

### 6.4. Agendamento inteligente

O sistema possuirá um mecanismo responsável por organizar os serviços selecionados pelo cliente, considerando:

- Disponibilidade dos profissionais.
- Habilitação dos profissionais para execução dos serviços.
- Duração individual dos procedimentos.
- Compatibilidade entre serviços.
- Ordem de seleção dos serviços.
- Preferências do cliente.
- Distribuição dos atendimentos entre profissionais.
- Redução da duração total do atendimento.
- Ausência de períodos ociosos durante o atendimento.

Serviços compatíveis poderão ser executados simultaneamente por profissionais distintos. Quando a simultaneidade não for possível, os serviços poderão ser realizados consecutivamente, desde que não existam intervalos ociosos.

O cliente poderá combinar escolhas manuais e automáticas de profissionais em um mesmo agendamento.

## 7. Funcionalidades de alto nível

| ID | Funcionalidade | Descrição |
|---|---|---|
| F01 | Gerenciamento de contas | Permitir cadastro, autenticação, recuperação de senha e gerenciamento de perfil. |
| F02 | Catálogo de serviços | Disponibilizar informações sobre os serviços oferecidos pelo estabelecimento. |
| F03 | Agendamento online | Permitir a solicitação de atendimentos com um ou mais serviços. |
| F04 | Agendamento inteligente | Organizar serviços e profissionais buscando reduzir a duração total do atendimento. |
| F05 | Gerenciamento de atendimentos | Permitir consulta, cancelamento e reagendamento. |
| F06 | Histórico de serviços | Disponibilizar informações sobre os serviços concluídos pelo cliente. |
| F07 | Gestão administrativa | Permitir o gerenciamento da agenda e das solicitações de atendimento. |
| F08 | Gestão de profissionais | Permitir o gerenciamento de profissionais, habilitações e disponibilidades. |
| F09 | Gestão de serviços | Permitir o gerenciamento dos serviços oferecidos pelo salão. |
| F10 | Gestão de clientes | Permitir o gerenciamento das informações dos clientes cadastrados. |
| F11 | Gestão de disponibilidade | Controlar expedientes, horários disponíveis e bloqueios. |
| F12 | Controle de solicitações | Gerenciar aprovação, recusa, expiração automática de solicitações e consideração do expediente administrativo no cálculo do prazo de expiração. |

## 8. Principais regras de negócio

- O sistema será destinado ao gerenciamento de um único salão.
- O catálogo de serviços poderá ser consultado sem autenticação.
- O cliente deverá possuir uma conta para realizar agendamentos online.
- Agendamentos solicitados online dependerão de aprovação administrativa.
- Solicitações pendentes deverão reservar os horários envolvidos.
- Os agendamentos pendentes expiram após duas horas corridas, contadas a partir da solicitação, quando realizada durante o expediente administrativo, ou a partir da próxima abertura administrativa, quando realizada fora do expediente.
- Caso o horário de início do atendimento seja atingido antes do término do prazo de aprovação, o agendamento deverá expirar imediatamente.
- Agendamentos registrados pelo administrador serão confirmados imediatamente, desde que exista disponibilidade.
- O cliente poderá cancelar ou reagendar atendimentos com antecedência mínima de duas horas.
- O reagendamento de atendimentos confirmados não exigirá nova aprovação quando houver disponibilidade.
- O reagendamento de solicitações pendentes deverá preservar seu status e prazo original de expiração.
- Caso um reagendamento não seja concluído, a reserva original deverá ser preservada.
- Um agendamento poderá conter múltiplos serviços.
- Serviços compatíveis poderão ser executados simultaneamente por profissionais distintos.
- Um profissional não poderá executar atendimentos conflitantes.
- A seleção de profissionais ocorrerá após a seleção da data e do horário.
- A atribuição automática considerará a quantidade de atendimentos dos profissionais no dia, utilizando a ordem de cadastro como critério de desempate.
- Contas criadas pelo administrador deverão ser ativadas pelo cliente por meio de um link enviado por e-mail.
- O pagamento dos serviços será realizado presencialmente.

## 9. Características de qualidade

O sistema deverá apresentar as seguintes características:

| Característica | Descrição |
|---|---|
| Usabilidade | Interface intuitiva, permitindo a realização de agendamentos sem dificuldades desnecessárias. |
| Responsividade | Adaptação a computadores, tablets e dispositivos móveis. |
| Acessibilidade | Interface que considere as necessidades de diferentes perfis de usuários. |
| Segurança | Proteção das credenciais, informações pessoais e funcionalidades restritas. |
| Privacidade | Tratamento adequado dos dados pessoais, considerando a legislação aplicável. |
| Desempenho | Consultas de disponibilidade e operações realizadas em tempo adequado. |
| Confiabilidade | Prevenção de conflitos e inconsistências nos agendamentos. |
| Manutenibilidade | Organização do código que facilite correções, testes e evoluções. |
| Compatibilidade | Funcionamento nos principais navegadores web. |
| Consistência visual | Utilização de uma identidade visual padronizada em toda a aplicação. |

Os critérios mensuráveis dessas características serão detalhados no documento de requisitos não funcionais.

## 10. Restrições

### 10.1. Restrições de negócio

- Atendimento exclusivo a um estabelecimento na versão inicial.
- Pagamentos realizados presencialmente.
- Ausência de acesso autenticado para profissionais.
- Aprovação administrativa obrigatória para solicitações online iniciais.

### 10.2. Restrições tecnológicas

O Bloom será desenvolvido inicialmente sem a utilização de frameworks, priorizando tecnologias nativas, simplicidade arquitetural e controle sobre a implementação.

| Camada | Tecnologia |
|---|---|
| Frontend | HTML5, CSS3 e JavaScript |
| Backend | Go (Golang), utilizando a biblioteca padrão net/http |
| Banco de dados | PostgreSQL |
| Comunicação | HTTP, API REST e JSON |
| Versionamento | Git e GitHub |
| Prototipação | Figma |
| Ambiente de desenvolvimento | Visual Studio Code |

A utilização de frameworks poderá ser reavaliada em versões futuras, conforme as necessidades de evolução do sistema.

A arquitetura detalhada será definida em documento específico.

## 11. Premissas e dependências

- Os administradores manterão atualizadas as informações de serviços, profissionais e horários.
- Os profissionais executarão os serviços conforme as disponibilidades cadastradas.
- Os usuários possuirão acesso à internet e a um navegador compatível.
- O cliente deverá fornecer um endereço de e-mail válido para utilizar as funcionalidades relacionadas à sua conta.
- O sistema dependerá de um serviço de envio de e-mails para ativação de contas e recuperação de senhas.
- A organização dos serviços simultâneos dependerá da definição adequada de suas compatibilidades.

## 12. Fora do escopo

As seguintes funcionalidades não fazem parte da versão inicial do Bloom:

- Gerenciamento de múltiplos salões ou filiais.
- Pagamentos online.
- Integração com gateways de pagamento.
- Aplicativos móveis nativos.
- Área autenticada para profissionais.
- Marketplace de serviços de beleza.
- Gerenciamento de estoque.
- Controle financeiro avançado.
- Programas de fidelidade.
- Integração com WhatsApp para notificações.
- Emissão de documentos fiscais.

Essas funcionalidades poderão ser avaliadas em versões futuras.

## 13. Riscos do projeto

| ID | Risco | Estratégia de mitigação |
|---|---|---|
| R01 | Conflitos entre agendamentos simultâneos. | Utilizar transações e mecanismos de controle de concorrência no banco de dados. |
| R02 | Complexidade do algoritmo de agendamento inteligente. | Desenvolver o algoritmo incrementalmente e realizar testes de diferentes cenários. |
| R03 | Configuração incorreta da compatibilidade entre serviços. | Validar as combinações permitidas e suas restrições. |
| R04 | Acesso indevido a informações pessoais. | Implementar autenticação, autorização e mecanismos de proteção de dados. |
| R05 | Falhas no envio de e-mails. | Implementar tratamento de erros e mecanismos de reenvio. |
| R06 | Crescimento excessivo do escopo. | Priorizar requisitos essenciais e controlar alterações de escopo. |
| R07 | Lentidão no cálculo de disponibilidade. | Realizar testes de desempenho e otimizar as consultas e o algoritmo. |

## 14. Critérios de sucesso

O produto será considerado bem-sucedido quando:

- Permitir que clientes realizem agendamentos online de maneira autônoma.
- Impedir a criação de reservas conflitantes para um mesmo profissional.
- Permitir o agendamento de múltiplos serviços em uma única solicitação.
- Organizar serviços simultâneos e sequenciais respeitando as restrições estabelecidas.
- Permitir que administradores gerenciem os atendimentos de forma centralizada.
- Disponibilizar aos clientes informações atualizadas sobre seus agendamentos.
- Preservar a integridade e a segurança das informações.
- Apresentar uma interface responsiva e consistente com a identidade visual do produto.
- Atender aos critérios de aceitação dos requisitos priorizados para a versão inicial.

## 15. Evolução do produto

O Bloom será desenvolvido de maneira incremental, priorizando as funcionalidades essenciais para o funcionamento do estabelecimento.

A evolução do sistema poderá considerar novas funcionalidades conforme a identificação de necessidades, a validação dos requisitos e os resultados obtidos durante sua utilização.

## 16. Histórico de versões

| Versão | Data | Autora | Descrição |
|---|---|---|---|
| 1.0 | 15/12/2026 | Elisa Correia Visconde | Elaboração inicial do Documento de Visão a partir das rodadas de elicitação de requisitos. |
| 1.1 | 30/12/2026 | Elisa Correia Visconde | Atualização da regra de expiração dos agendamentos pendentes e inclusão da configuração do expediente administrativo. |