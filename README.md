# miniguia-estudos-notebooklm

Este é um desafio prático, desenvolvido em um bootcamp da DIO. O objetivo é explorar o uso e os recursos disponíveis do NotebookLM para criar um caderno temático de estudos.

## 🎯 Contexto e Objetivo

O assunto escolhido foi **Arquitetura e Engenharia de Software**. O objetivo é ter um assistente de estudos que me auxilie no aprendizado sobre o ciclo de vida de um software, desde a elaboração do projeto até a fase final, explicando detalhadamente cada processo no caminho.

O foco é ter um guia de estudos e também um mecanismo de consulta inteligente, por exemplo, para buscar termos técnicos como *Metodologias Ágeis*.

---

## 📚 Fontes

### 🎥 Vídeos

* [Vídeo no YouTube 1](https://www.youtube.com/watch?v=yApUBRQd96I)
* [Vídeo no YouTube 2](https://www.youtube.com/watch?v=JbgKl9eIQgY)

### 📄 Textos

* [Tipos de Arquiteturas de Software - TrueChange Blog](https://truechange.com.br/blog/tipos-de-arquiteturas-de-software/)
* [Desenvolvimento ou Consultoria em Arquitetura de Software: Como Escolher? - SoftDesign Blog](https://www.softdesign.com.br/blog/desenvolvimento-ou-consultoria-em-arquitetura-de-software-como-escolher/)
* [Engenharia de Software - Mercado Online Digital](https://mercadoonlinedigital.com/blog/engenharia-de-software/)
* [Arquitetura e Engenharia de Software - Marcelo MG (Medium)](https://medium.com/@marcelomg21/arquitetura-e-engenharia-de-software-3390030f22d3)

---

## 💬 Prompts e Respostas

### 1. Definição Geral

> **Prompt:** Defina de forma clara e objetiva o que é Arquitetura e Engenharia de Software. A resposta deve conter 2 parágrafos, sendo 1 parágrafo para cada tema.
> * **Componentes do prompt:** Instrução Clara + Indicação + Formato de saída.
> 
> 

#### 💡 Resposta

A arquitetura de software é a estrutura fundamental que define os componentes de um sistema, suas propriedades externas e os relacionamentos entre eles, servindo como uma representação estratégica de como a solução deve funcionar, evoluir e se adaptar. Ela opera em uma dimensão de alto nível, focando em decisões críticas sobre padrões técnicos, protocolos de comunicação e restrições, visando maximizar atributos de qualidade essenciais, como escalabilidade, segurança e desempenho, para que o sistema sustente as necessidades de negócio a longo prazo.

A engenharia de software é uma disciplina abrangente que aplica princípios científicos e abordagens estruturadas a todas as fases do ciclo de vida de um sistema, desde a sua concepção inicial e análise de requisitos até o desenvolvimento, testes e manutenção contínua. O seu objetivo central é transformar a produção de software em um processo sistemático, replicável e mensurável, integrando ferramentas, métodos e modelos de processo para garantir a entrega de produtos robustos, confiáveis e de alta qualidade que atendam rigorosamente às exigências do mercado e dos usuários.

---

### 2. Modelagem de Sistemas Reais

> **Prompt:** Para modelar um sistema real, quais os primeiros passos lógicos? Liste os primeiros passos e conceitos que devem ser aprendidos e gere um guia de evolução com os próximos passos para a construção e manutenção de um sistema real. Lembre-se de que estamos falando de um Sistema Real e de todos os processos e metodologias que estão envolvidos.
> * **Prompt adicional:** Reescreva a resposta removendo as formatações, deixando apenas os textos e suas separações por tópicos.
> * **Componentes do Prompt:** Instrução + Especificar estrutura de saída + Repetir a instrução no final.
> 
> 

#### 💡 Resposta

#### Primeiros Passos e Conceitos Iniciais

1. **Engenharia de Requisitos**
Antes de desenhar, você deve descobrir o que o sistema precisa fazer. Isso envolve a Elicitação de Requisitos, distinguindo entre requisitos funcionais, que descrevem as ações do sistema, e atributos de qualidade, como escalabilidade, segurança e performance.
2. **Modelagem de Contexto (C4 Nível 1)**
Use o Modelo C4 para criar o diagrama de contexto. Ele mostra como o sistema interage com usuários e outros sistemas externos, definindo as fronteiras da solução sem entrar em detalhes técnicos.
3. **Definição de Estilo Arquitetural**
Escolha o padrão que guiará a composição do sistema. Para sistemas reais, a decisão comum ocorre entre o Monolito, pela simplicidade inicial, ou Microsserviços, para escalabilidade granular, baseando-se sempre em análise de *trade-offs*.
4. **Diagrama de Contêineres (C4 Nível 2)**
Identifique as unidades de execução, como aplicações web, aplicativos móveis e bancos de dados, e como elas se comunicam por meio de protocolos e APIs.

#### Guia de Evolução: Construção e Manutenção

* **Construção com Qualidade (SDLC):**
* **TDD e BDD:** Implemente testes automatizados desde o início para garantir que o código atenda aos requisitos e seja fácil de refatorar.
* **CI/CD (DevOps):** Automatize o pipeline de entrega utilizando Integração e Entrega Contínua para realizar múltiplos *deploys* por dia sem interromper o serviço.


* **Manutenção e Operação:**
* **Gerência de Configuração:** Utilize ferramentas como Git para controle de versão e gerencie mudanças por meio de *branches* e *merges* controlados.
* **Resiliência e Monitoramento:** Aplique padrões como *Circuit Breakers* para evitar falhas em cascata em sistemas distribuídos e monitore a saúde do sistema além da acurácia básica.
* **Gestão de Legados:** Entenda que a estrutura do software se degrada conforme é alterada. A evolução contínua e a reengenharia são necessárias para manter o sistema útil a longo prazo.



---

## 📑 Miniguia de Estudos

### Resumo Estruturado: Engenharia e Arquitetura de Software

A **Engenharia de Software** é a disciplina que aplica abordagens estruturadas e científicas a todas as fases do ciclo de vida de um sistema, desde a concepção e análise de requisitos até o desenvolvimento, testes e manutenção. Seu objetivo é transformar a produção de software em um processo sistemático, replicável e mensurável, garantindo produtos robustos e confiáveis.

A **Arquitetura de Software**, por sua vez, é a estrutura fundamental que define os componentes de um sistema, suas propriedades e relacionamentos. Ela atua em uma dimensão estratégica de alto nível, focando em decisões críticas sobre padrões técnicos e protocolos para maximizar atributos de qualidade como escalabilidade e segurança.

O processo de construção de um sistema real segue uma lógica evolutiva:

1. **Engenharia de Requisitos:** Identificação do que o sistema deve fazer (requisitos funcionais) e de como deve se comportar (requisitos não funcionais).
2. **Modelagem e Design:** Uso de ferramentas como o **Modelo C4** para criar mapas visuais do código em diferentes níveis de detalhe (Contexto, Contêiner, Componente e Código).
3. **Implementação e Testes:** Adoção de práticas como **TDD** (*Test-Driven Development*) e padrões de projeto (*Design Patterns*) para garantir um código limpo e extensível.
4. **DevOps e Evolução:** Integração e entrega contínuas (**CI/CD**) para automação de lançamentos e gestão da evolução do sistema para evitar a degradação da estrutura ao longo do tempo.

---

### Glossário de Conceitos Aprendidos

* **Atributos de Qualidade (Requisitos Não Funcionais):** Características como desempenho, segurança e disponibilidade que a arquitetura deve sustentar.
* **Modelo C4:** *Framework* hierárquico para descrever a arquitetura de software através de quatro níveis de "zoom".
* **Monólito:** Estilo arquitetural onde todas as funcionalidades estão integradas em um único bloco de código.
* **Microsserviços:** Abordagem que segmenta o sistema em serviços independentes que se comunicam entre si, facilitando a escalabilidade granular.
* **SOLID:** Conjunto de cinco princípios de *design* para tornar o código mais compreensível, flexível e fácil de manter.
* **TDD (*Test-Driven Development*):** Técnica onde se escreve o teste antes do código funcional para guiar o desenvolvimento.
* **CI/CD (Consolidação e Entrega Contínua):** Práticas de DevOps para automatizar a integração de código e o envio para a produção com frequência e segurança.
* **Trade-off:** Análise consciente das vantagens e desvantagens de cada decisão técnica, entendendo que não há solução perfeita, apenas a mais adequada ao contexto.

---

### Prompts Reutilizáveis

1. "Explique a diferença entre requisitos funcionais e não funcionais usando um exemplo de sistema de e-commerce."
2. "Quais são os 4 níveis do Modelo C4 e qual público-alvo cada diagrama deve atender?"
3. "Compare as vantagens e desvantagens de uma arquitetura monolítica versus microsserviços para uma startup em estágio inicial."
4. "O que são os princípios SOLID e como eles ajudam a evitar o endividamento técnico?"
5. "Descreva o ciclo de vida do TDD (*Red-Green-Refactor*) e por que ele é importante para a qualidade do código."
6. "Como as práticas de CI/CD e a cultura DevOps eliminam o problema do 'funciona na minha máquina'?"
7. "Explique como o padrão *Circuit Breaker* e a Engenharia do Caos (*Chaos Engineering*) da Netflix ajudam a evitar falhas em cascata em microsserviços."
8. "Quais são os 5 padrões arquiteturais principais para sistemas de IA de produção, como o uso de *Feature Stores* e a divisão *Offline-Online*?"
