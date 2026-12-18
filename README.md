# SAVIA | Documentação técnica

## Identificação acadêmica

**Título oficial do TCC:** Desenvolvimento de uma Plataforma de Estudos Gamificada para Complemento da Formação no Ensino Superior.

**Software:** SAVIA  
**Slogan:** Aprenda. Pratique. Evolua.

- **Autora:** Jenyffer Bastos Sacramento
- **Instituição:** Universidade Internacional (UNINTER)
- **Curso:** Engenharia de Software
- **Turma:** 2023/09

## Estrutura do repositório

- [`frontend/`](frontend/): imagens das telas da plataforma.
- [`backend/`](backend/): diagramas da arquitetura geral e do fluxo do backend.
- [`database/`](database/): diagramas da modelagem MongoDB e da persistência do progresso.
- [`marca/`](marca/): logotipo, ícone e identidade visual.
- [`documentacao/`](documentacao/): documentação técnica.

## 1. Objetivo e público-alvo

A SAVIA é uma plataforma educacional gamificada que apoia estudantes do ensino superior na revisão de conteúdos fundamentais do ensino médio. O público-alvo são estudantes que desejam retomar conceitos básicos e praticar conteúdos em uma experiência organizada por áreas e trilhas de aprendizagem.

As áreas de estudo são Matemática, Língua Portuguesa e Ciências da Natureza.

## 2. Nome e conceito

O nome SAVIA é inspirado na palavra espanhola *savia*, que significa “seiva” em português. Na natureza, a seiva transporta nutrientes essenciais e contribui para o crescimento das plantas. A metáfora representa o conhecimento como elemento que nutre a aprendizagem e favorece o desenvolvimento acadêmico.

**Slogan:** Aprenda. Pratique. Evolua.

O conceito visual do símbolo combina um livro aberto, associado ao conhecimento, com uma folha que nasce do livro, representando crescimento e desenvolvimento.

## 3. Identidade visual

A direção visual utiliza azul como cor predominante, com fundo claro, cartões discretos, cantos levemente arredondados, sombras suaves e detalhes dourados restritos a elementos de pontuação e conquista.

| Cor | Código |
|---|---|
| Azul-marinho | `#12345A` |
| Azul principal | `#2563A6` |
| Azul-claro | `#A9CDEB` |
| Branco | `#FFFFFF` |
| Off-white | `#F5F8FC` |
| Dourado suave | `#F2C66D` |

Tipografia: Inter. Ícones: Lucide, com estilo consistente. A interface mantém contraste, legibilidade e aparência profissional, evitando excesso de cores e elementos decorativos que prejudiquem a leitura.

## 4. Funcionalidades

- **RF01:** exibir e permitir a seleção das áreas de estudo.
- **RF02:** exibir trilhas de aprendizagem e suas unidades.
- **RF03:** apresentar questões de múltipla escolha para o estudante responder.
- **RF04:** apresentar feedback após a resposta.
- **RF05:** calcular e apresentar pontos obtidos.
- **RF06:** apresentar o progresso da sessão de estudo.
- **RF07:** apresentar materiais e recursos educacionais externos complementares.

As informações de progresso, pontuação, nível e conteúdo exibidas nas telas são exemplos ilustrativos.

## 5. Requisitos não funcionais e decisões visuais

- **RNF01: Responsividade:** a interface contempla a organização desktop e a adaptação mobile do Dashboard. A navegação e os cartões são reorganizados para larguras menores.
- **RNF02: Usabilidade:** as telas mantêm cabeçalho, navegação, hierarquia tipográfica, ações e padrões de cartões consistentes.
- **RNF03: Privacidade:** as telas não apresentam dados pessoais reais de estudantes. O perfil aparece apenas como identificação genérica.

## 6. Telas da plataforma

1. [`frontend/dashboard.png`](frontend/dashboard.png): visão geral, progresso, pontos, nível, áreas e retomada do estudo.
2. [`frontend/trilhas.png`](frontend/trilhas.png): trilhas organizadas por área e indicação de andamento.
3. [`frontend/detalhes-trilha.png`](frontend/detalhes-trilha.png): descrição e unidades de uma trilha.
4. [`frontend/conteudo-unidade.png`](frontend/conteudo-unidade.png): conteúdo didático e navegação entre unidades.
5. [`frontend/exercicios.png`](frontend/exercicios.png): questão de múltipla escolha e progresso da sessão.
6. [`frontend/resultado.png`](frontend/resultado.png): feedback, indicação de acerto, pontuação e resumo da sessão.
7. [`frontend/meu-progresso.png`](frontend/meu-progresso.png): progresso geral, pontos, unidades concluídas e andamento por trilha.
8. [`frontend/materiais-complementares.png`](frontend/materiais-complementares.png): recursos educacionais externos organizados por área.
9. [`frontend/dashboard-mobile.png`](frontend/dashboard-mobile.png): versão mobile do Dashboard.

## 7. Relação entre requisitos e telas

| Requisito | Telas correspondentes |
|---|---|
| RF01: seleção de áreas | Dashboard, Trilhas, Dashboard mobile |
| RF02: trilhas e unidades | Trilhas, Detalhes da trilha, Conteúdo da unidade |
| RF03: questões de múltipla escolha | Exercícios |
| RF04: feedback após resposta | Resultado |
| RF05: pontos obtidos | Dashboard, Resultado, Meu Progresso |
| RF06: progresso da sessão | Exercícios, Resultado |
| RF07: materiais externos | Materiais complementares |

## 8. Tecnologias

- **Frontend:** React com TypeScript, para estruturar a interface e manter tipagem estática.
- **Backend:** Node.js com Express.js, para disponibilizar a API e organizar rotas e regras de negócio.
- **ODM:** Mongoose, para definir schemas, models, validações e referências entre documentos MongoDB.
- **Comunicação:** API REST, com troca de requisições e respostas HTTP.
- **Banco de dados:** MongoDB, utilizando coleções e documentos.

## 9. Arquitetura geral

O fluxo de alto nível é:

**Estudante → Frontend React/TypeScript → API REST → Backend Node.js/Express → MongoDB.**

Os módulos lógicos são:

- **Usuários:** dados de conta e atributos de pontuação/nível.
- **Áreas de estudo:** áreas disponíveis na plataforma.
- **Trilhas:** percursos de aprendizagem vinculados a uma área.
- **Unidades e conteúdos:** conteúdo didático organizado dentro das trilhas.
- **Questões:** enunciados, alternativas e informações de correção.
- **Pontuação:** cálculo e atualização dos pontos obtidos.
- **Progresso:** acompanhamento das unidades concluídas e do andamento da trilha.

O diagrama [`backend/arquitetura-geral.png`](backend/arquitetura-geral.png) (e sua [versão SVG](backend/arquitetura-geral.svg)) apresenta esse fluxo e os módulos lógicos. O diagrama [`backend/fluxo-backend.png`](backend/fluxo-backend.png) (e sua [versão SVG](backend/fluxo-backend.svg)) apresenta a organização interna: requisição, rotas, controllers, regras de negócio, Mongoose e persistência.

## 10. Modelagem do MongoDB

A modelagem é documental. As entidades abaixo representam **coleções**, não tabelas relacionais. Referências entre documentos utilizam identificadores `ObjectId`.

| Coleção | Campos principais | Referências |
|---|---|---|
| `Users` | nome, e-mail, `passwordHash`, `totalPoints`, `currentLevel` | identificador do usuário |
| `Subjects` | nome, descrição | identificador da área |
| `LearningPaths` | título, descrição | `subjectId` |
| `Lessons` | título, descrição, conteúdo | `learningPathId` |
| `Questions` | enunciado, alternativas, resposta correta, explicação | `lessonId` |
| `StudyProgress` | unidades concluídas, percentual de progresso | `userId`, `learningPathId` |
| `ActivityAttempts` | resposta selecionada, indicação de acerto, pontos obtidos | `userId`, `questionId` |

### Cuidados de modelagem

- `passwordHash` representa um resumo criptográfico da senha, nunca a senha em texto puro.
- A resposta correta de uma questão não deve ser exposta ao estudante antes da correção.
- As referências são identificadores de documentos; não implicam chaves estrangeiras obrigatórias como em um banco relacional.

O diagrama [`database/modelagem-mongodb.png`](database/modelagem-mongodb.png) (e sua [versão SVG](database/modelagem-mongodb.svg)) apresenta as sete coleções e suas referências `ObjectId`. Os schemas e models utilizam Mongoose.

## 11. Persistência do progresso

O diagrama [`database/fluxo-persistencia-progresso.png`](database/fluxo-persistencia-progresso.png) (e sua [versão SVG](database/fluxo-persistencia-progresso.svg)) apresenta o fluxo de persistência:

1. O estudante responde a uma questão.
2. O sistema avalia a resposta.
3. A tentativa é registrada em `ActivityAttempts`.
4. A pontuação é atualizada em `Users`.
5. O progresso da trilha é atualizado em `StudyProgress`.
6. O resultado e o feedback são devolvidos ao frontend.
