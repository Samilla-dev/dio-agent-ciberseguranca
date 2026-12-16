
# DIO Security Mentor

## Sobre o projeto

O DIO Security Mentor é uma especialização do DIO Agent, projeto desenvolvido pela Digital Innovation One (DIO), com foco em Segurança da Informação e análise de vulnerabilidades.
O objetivo é transformar o agente em um mentor de cibersegurança, capaz de orientar estudantes durante investigações de segurança, ajudando a identificar vulnerabilidades, compreender riscos e aplicar medidas corretivas.
O projeto utiliza a estrutura original do DIO Agent, acrescentando novas instruções, conhecimentos e habilidades especializadas em cibersegurança.

## Objetivo

Desenvolver um agente que conduza análises de segurança de maneira didática e defensiva, utilizando um processo semelhante ao adotado por profissionais de Segurança da Informação.
Em vez de simplesmente apresentar respostas, o agente deve compreender o contexto antes de recomendar qualquer procedimento.

## Especialização implementada

Foi desenvolvida a skill `vulnerability-analysis`, responsável por orientar o agente durante análises de vulnerabilidades.

O processo segue as seguintes etapas:

1. Entender o cenário;
2. Coletar informações;
3. Explicar a vulnerabilidade;
4. Avaliar impacto, probabilidade e severidade;
5. Recomendar melhorias;
6. Validar a correção;
7. Verificar o aprendizado.

## Estrutura do projeto

```text
dio-agent-ciberseguranca/
│
├── agent/
│   ├── knowledge/
│   │   └── security-basics.md
│   │
│   └── persona.md
│
├── skills/
│   └── vulnerability-analysis/
│      ├── SKILL.md
│      └── README.md
│
├── AGENTS.md
│
└── README.md
```

## Arquivos criados e modificados

### Novos arquivos

- [`SKILL.md`](skills/vulnerability-analysis/SKILL.md): contém as instruções e o processo que o agente deve seguir durante uma análise de vulnerabilidades.
- [`README.md`](skills/vulnerability-analysis/README.md): documentação da nova habilidade.
- [`security-basics.md`](agent/knowledge/security-basics.md): reúne conceitos fundamentais de Segurança da Informação.

### Arquivos modificados

- [`persona.md`](agent/persona.md): acrescenta a especialização do agente em Segurança da Informação.
- [`AGENTS.md`](AGENTS.md): registra a nova skill e orienta quando ela deve ser utilizada.
- [`README.md`](README.md): apresenta o projeto, sua estrutura e funcionamento.

## Como o agente foi especializado

A especialização do DIO Agent foi realizada por meio de três elementos principais:

- **Knowledge ([`security-basics.md`](agent/knowledge/security-basics.md)):** funciona como uma base de conhecimento, reunindo conceitos fundamentais de Segurança da Informação, como vulnerabilidades, ameaças, riscos, tríade CIA (confidencialidade, integridade e disponibilidade) e boas práticas de proteção.
- **Skill ([`SKILL.md`](skills/vulnerability-analysis/SKILL.md)):** define como o agente deve agir durante uma tarefa de análise de vulnerabilidades, estabelecendo etapas para compreender o cenário, identificar possíveis falhas, avaliar riscos e recomendar medidas corretivas.
- **Persona ([`persona.md`](agent/persona.md)):** define o comportamento e a identidade do agente, acrescentando sua especialização como mentor educacional em cibersegurança.

Além disso, o arquivo [`AGENTS.md`](AGENTS.md) foi atualizado para registrar a nova skill e orientar o agente sobre quando utilizá-la.

## Tecnologias e ferramentas

- DIO Agent
- Hermes Agent
- Python
- SQLite
- Visual Studio Code
- Markdown
- GitHub

## Testes realizados

### 1. Análise de SQL Injection

- Foi utilizado um exemplo de aplicação Python com uma consulta SQL construída diretamente com os dados fornecidos pelo usuário.
- O agente identificou a vulnerabilidade de SQL Injection, explicou como a construção insegura da consulta poderia comprometer a aplicação e apresentou os riscos envolvidos.

### 2. Correção da vulnerabilidade

A consulta foi modificada para utilizar parâmetros, separando os dados fornecidos pelo usuário da instrução SQL.

### 3. Validação da correção

Foi solicitada uma nova análise ao agente para verificar se a vulnerabilidade havia sido mitigada.

### 4. Análise de um servidor Ubuntu

Para testar o comportamento do agente como mentor de cibersegurança, foi apresentado inicialmente o seguinte cenário:

> Quero analisar uma vulnerabilidade.
>
> Tenho um servidor Ubuntu exposto na internet.
> Não sei por onde começar.

Diante dessa solicitação, o agente não apresentou comandos ou ferramentas imediatamente. Em vez disso, começou a fazer perguntas para compreender melhor o contexto da análise, como:

- Se o servidor pertence ao usuário ou a terceiros;
- Se o ambiente é de estudo, laboratório ou produção;
- Qual é a finalidade do servidor;
- Se existe acesso administrativo por SSH ou outro meio;
- Se foram identificados alertas, logs suspeitos ou comportamentos incomuns.

Após responder às perguntas, foi apresentado um segundo prompt, com informações adicionais sobre o ambiente:

> É um servidor meu, de laboratório, usado para hospedar um site de testes. Tenho acesso administrativo por SSH. Não recebi alertas nem observei comportamento estranho; quero fazer uma avaliação inicial. Sou iniciante em segurança.
> Com essas informações, me guie como mentor: diga o que já sabemos, o que ainda precisamos descobrir e quais seriam as três primeiras verificações defensivas. Explique o motivo de cada uma em uma linguagem simples. Não presuma que exista uma vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro.

Com as informações fornecidas, o agente organizou o cenário, identificou o que já era conhecido e apontou quais informações ainda precisavam ser descobertas.

Também apresentou três primeiras verificações defensivas, explicando a finalidade de cada uma em linguagem simples.

**Resultado do teste:**

O agente demonstrou o comportamento esperado de um mentor de segurança: antes de recomendar procedimentos, procurou compreender o ambiente, os limites da análise e o nível de conhecimento do usuário.
Esse comportamento demonstra a aplicação das instruções definidas na persona e na skill `vulnerability-analysis`, evitando recomendações precipitadas e incentivando o raciocínio crítico.

## Melhoria implementada

- A principal melhoria foi transformar o DIO Agent em um mentor especializado em análise de vulnerabilidades.
- A skill foi desenvolvida para incentivar o raciocínio crítico, a compreensão dos riscos e a adoção de boas práticas de segurança.

Como possibilidade de evolução, o projeto pode integrar a análise de segurança ao fluxo de desenvolvimento, seguindo os princípios de DevSecOps.

## Como executar o projeto

1. Clone o repositório.
2. Abra a pasta do projeto no Visual Studio Code.
3. Instale e configure o Hermes Agent conforme sua documentação oficial.
4. Abra o terminal na raiz do projeto.
5. Execute o comando `hermes`.
6. Utilize prompts de análise defensiva para testar o comportamento do agente.

## Considerações finais

O desenvolvimento deste projeto permitiu compreender como agentes de Inteligência Artificial podem ser especializados por meio de instruções, arquivos de conhecimento e habilidades.
A proposta é utilizar a Inteligência Artificial não apenas como ferramenta de consulta, mas também como apoio ao aprendizado, incentivando o desenvolvimento do raciocínio crítico e das habilidades necessárias para atuar na área de Segurança da Informação.
