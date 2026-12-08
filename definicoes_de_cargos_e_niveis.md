# GameLab
## Documento Oficial de Definições de Cargos e Níveis

---

## 1. Finalidade do Documento

Este documento estabelece as **definições oficiais de cargos e níveis de atuação** nos projetos desenvolvidos no **GameLab**, com o objetivo de:

- Padronizar responsabilidades e expectativas
- Garantir progressão formativa dos participantes
- Facilitar avaliação, acompanhamento e certificação
- Promover organização e transparência nos projetos

---

## 2. Estrutura de Cargos do GameLab

Os projetos do GameLab podem conter, entre outros, os seguintes cargos:

- Programador(a)
- Artista
- Game Designer
- Level Designer
- Comunicador(a)
- Designer de Som
- Músico(a)
- Testador(a)

> Observação: um mesmo membro pode acumular cargos, desde que as responsabilidades estejam claramente definidas, a carga horária esteja de acordo e aprovadas pela coordenação do laboratório.

---

## 3. Estrutura de Cargos e Atribuições

As seções a seguir definem as atribuições oficiais de cada cargo nos projetos do GameLab. As responsabilidades descritas são **independentes do nível hierárquico**, devendo ser exercidas com maior ou menor autonomia conforme o nível do membro.

---

### 3.1 Programador(a)

**Responsabilidades principais**
- **Implementar mecânicas, sistemas e funcionalidades do jogo conforme o Game Design Document (GDD)**
- Desenvolver sistemas centrais (movimentação, combate, IA, câmera, UI, persistência, etc.)
- Integrar arte, animações, efeitos sonoros e música ao motor de jogo
- Garantir estabilidade, performance e correção de erros
- **Manter organização, versionamento (Git) e documentação do código**

**Responsabilidades complementares**
- Criar ferramentas internas ou scripts de apoio
- Apoiar a prototipação técnica de ideias de design
- Colaborar em decisões técnicas do projeto

---

### 3.2 Artista

**Responsabilidades principais**
- Criar a identidade visual do jogo
- **Produzir sprites, tilesets, ícones e cenários**
- Definir paleta de cores e estilo artístico
- Garantir consistência visual dos assets

**Responsabilidades complementares**
- Trabalhar com Level Design na criação de cenários
- Ajustar assets conforme restrições técnicas
- Organizar e documentar assets visuais

---

### 3.3 Game Designer

**Responsabilidades principais**
- Definir a visão geral do jogo e a experiência do jogador
- **Criar, manter e atualizar o Game Design Document (GDD)**
- Definir regras, mecânicas, sistemas, progressão, inimigos, NPCs, entre outros
- Balancear dificuldade, ritmo e recompensas
- Validar se o jogo atende aos objetivos do projeto

**Responsabilidades complementares**
- Conduzir e analisar playtests
- Ajustar o design com base em feedback e métricas
- Alinhar decisões com as demais áreas

---

### 3.4 Level Designer

**Responsabilidades principais**
- **Projetar níveis, fases e mapas jogáveis**
- Definir fluxo do jogador, desafios e pontos de interesse
- Criar, manter e atualizar o Level Design Document (LDD)
- Trabalhar pacing, curva de aprendizado e progressão
- Montar níveis utilizando ferramentas do motor de jogo

**Responsabilidades complementares**
- Ajustar níveis com base em playtests
- Trabalhar em conjunto com Game Design e Arte
- Documentar layouts e decisões de fase
  
---

### 3.5 Comunicador

**Responsabilidades principais**
- **Criar postagens em redes sociais e sites oficiais**
- Divulgar eventos, cursos e jogos desenvolvidos
- Compilar feedbacks de usuários
- Firmar parcerias existentes e buscar novas parcerias.

**Responsabilidades complementares**
- Planejar campanhas de marketing

---

### 3.6 Designer de Som

**Responsabilidades principais**
- **Criar efeitos sonoros para ações, ambientes e feedbacks**
- Definir identidade sonora do jogo
- Garantir coerência entre som e jogabilidade
- Trabalhar timing e impacto sonoro

**Responsabilidades complementares**
- Editar, tratar e otimizar arquivos de áudio
- Organizar biblioteca de sons
- Apoiar integração técnica dos áudios

---

### 3.7 Músico(a)

**Responsabilidades principais**
- **Encontrar/Compor trilhas sonoras originais para o jogo**
- Definir identidade musical e atmosfera
- Produzir músicas para diferentes estados do jogo
- Criar loops musicais suaves e coerentes

**Responsabilidades complementares**
- Ajustar mixagem e volume
- Trabalhar em conjunto com Sound Design
- Revisar trilhas com base em feedback do time

---

### 3.8 Testador(a)

**Responsabilidades principais**
- Testar novas versões de jogos lançados em busca de bugs e pontos de melhoria.
- Compartilhar com a equipe os pontos de melhoria encontrados.

**Responsabilidades complementares**
- .

---

## 4. Estrutura de Níveis

Todos os cargos seguem a mesma **escala de níveis**, que representa o grau de autonomia, impacto e responsabilidade do membro dentro do projeto:

- Estagiário(a)
- Júnior 
- Pleno 
- Sênior
- Líder

A progressão de nível não é automática e depende de resultado em prova de nivelamento, ou indicação por supervisor através de **avaliação técnica, comportamental e de impacto no projeto**

```mermaid
graph TD
    LTEST[Líder] --> TESTESENIOR[Sênior]
    LTEST --> TESTEPLENO[Pleno]
    
    TESTESENIOR  --> TESTEJUNIOR[Júnior]
    TESTEPLENO   --> TESTEESTAGIO[Estagiário]
    
```

---

### 4.1 Estagiário(a)

**Perfil geral:** Formação inicial e aprendizado orientado.

- Aprende ferramentas, pipeline e processos do GameLab
- Executa tarefas simples e bem delimitadas sob supervisão direta
- Participa das reuniões principalmente para aprendizado
- Não toma decisões técnicas ou criativas relevantes

**Autonomia:** Muito baixa  
**Impacto:** Baixo e supervisionado  
**Supervisor:** Pleno

---

### 4.2 Júnior

**Perfil geral:** Execução guiada.

- Executa tarefas simples de forma consistente e de baixa complexidade
- Compreende o fluxo básico de trabalho
- Demonstra entendimento do propósito das tarefas
- Planeja o próprio trabalho dentro de escopos definidos
- Solicita ajuda de forma objetiva
- Começa a sugerir melhorias pontuais

**Autonomia:** Baixa a média  
**Impacto:** Componentes específicos  
**Supervisor:** Sênior

---

### 4.3 Pleno I

**Perfil geral:** Execução independente.

- Apoia estagiários
- Atua com autonomia em tarefas de média e alta complexidade
- Considera impactos do próprio trabalho em outras áreas
- Propõe soluções alinhadas às restrições do projeto
- Entrega com previsibilidade e qualidade

**Autonomia:** Média a alta  
**Impacto:** Funcionalidades completas  
**Supervisor:** Líder

---

### 4.4 Pleno II

**Perfil geral:** Otimização e referência técnica.

- Atua como referência para níveis júnior
- Executa tarefas complexas de forma independente
- Entende o projeto de forma global
- Melhora processos e pipelines existentes
- Antecipa riscos técnicos ou criativos

**Autonomia:** Alta  
**Impacto:** Sistemas centrais  
**Supervisor:** Líder

---

### 4.5 Sênior

**Perfil geral:** Liderança técnica e funcional.

- Mentora ativamente membros menos experientes
- Lidera frentes, módulos ou subsistemas
- Atua na definição de escopo e prioridades
- Revisa e valida trabalho de outros membros
- Atua como ponte entre áreas do projeto

**Autonomia:** Muito alta  
**Impacto:** Amplo  
**Supervisor:** Líder

---

### 4.6 Líder

**Perfil geral:** Direção e sustentabilidade do projeto.

- Define diretrizes técnicas, padrões e boas práticas
- Toma decisões críticas de alto impacto
- Atua diretamente na formação da equipe
- Antecipa riscos de longo prazo
- Representa a área e o projeto institucionalmente

**Autonomia:** Muito alta  
**Impacto:** Global  
**Supervisor:** Coordenador Geral

---

## 5. Avaliação e Progressão

A progressão de nível no GameLab considera:

- Qualidade técnica ou criativa das entregas
- Grau de autonomia demonstrado
- Impacto real no projeto
- Comunicação e trabalho em equipe
- Compromisso com prazos e documentação

A avaliação é realizada pela **Coordenação do Geral**, envolvendo os líderes da área.

---

## 6. Estrutura de Liderança e Coordenação

Esta seção define as atribuições dos cargos de **coordenação e liderança** nos projetos do GameLab, conforme a hierarquia organizacional adotada pelo laboratório para projetos autorais. Esses cargos possuem caráter **formativo, organizacional e estratégico**, sendo responsáveis por garantir o alinhamento entre objetivos acadêmicos, técnicos e criativos dos projetos.

```mermaid
graph TD
    COORD[Coordenador Geral]

    COORD --> LPRO[Líder de Programação ]
    COORD --> LCRI[Líder Criativo ]
    COORD --> LART[Líder de Arte ]
    COORD --> LCOM[Líder de Comunicação ]
    COORD --> LTEST[Líder de QA e Teste ]

    %% Programação
    LPRO[Líder de Programação ] --> PROGSENIOR[Programador Sênior]
    LPRO[Líder de Programação ] --> PROGPLENO[Programador Pleno]
    
    %% Criativo
    LCRI --> GAMEDESIGN[Game Designer ]
    LCRI --> LEVELDESIGN[Level Designer ]
    LCRI --> UIDESIGN[UI/UX Designer ]
    
    %% Arte
    LART --> ARTPIXEL[Artista Pixel Art]
    LART --> ART2D[Artista Digital]
    LART --> ARTUI[Artista UI/UX]
    LART --> ART3D[Modelador 3D]
    LART --> ARTANIM[ANIMADOR]
    
    %% Comunicação
    LCOM --> COMREDE[Comunicador Rede Social]
    LCOM --> COMBLOG[Comunicador Blogs]
    LCOM --> COMINST[Comunicador Institucional]
    
    %% QA e Teste
    LTEST --> TESTER[Testador]
    
```

### 6.1. Coordenador(a) Geral

**Função:** Responsável máximo pela gestão acadêmica, administrativa e estratégica do laboratório.

**Atribuições:**

- Definir diretrizes gerais do laboratório e alinhar os projetos aos objetivos institucionais
- Supervisionar todos os projetos em andamento
- Mediar a relação entre o laboratório, a universidade e parceiros externos
- Validar cronogramas gerais, entregas macro e resultados finais
- Avaliar desempenho dos coordenadores de projeto
- Deliberar sobre entrada, permanência e desligamento de membros
- Garantir o cumprimento dos editais, chamadas, regulamento interno e boas práticas acadêmicas

---

### 6.2. Coordenador(a) de Projeto

**Função:** Responsável pela coordenação geral de um projeto específico do laboratório.

**Atribuições:**

- Planejar e gerenciar o desenvolvimento do projeto como um todo
- Garantir alinhamento entre programação, arte e design
- Definir metas, marcos e prioridades do projeto
- Organizar reuniões gerais do projeto
- Acompanhar o desempenho dos líderes de área
- Reportar progresso, riscos e necessidades ao Coordenador do Laboratório
- Zelar pela documentação do projeto
- Garantir a coerência criativa e técnica do jogo

---

### 6.3. Líder de Programação

**Função:** Responsável pela liderança técnica da equipe de desenvolvimento de software.

**Atribuições:**

- Definir arquitetura técnica e padrões de código do projeto
- Distribuir tarefas entre os programadores
- Garantir qualidade, legibilidade e versionamento do código
- Integrar sistemas de gameplay, UI e ferramentas internas
- Trabalhar em conjunto com Game Design e UI/UX
- Auxiliar na formação técnica dos membros menos experientes
- Reportar progresso e dificuldades ao Coordenador de Projeto

---

### 6.4. Líder Criativo

**Função:** Responsável pela visão criativa e conceitual do projeto.

**Atribuições:**

- Definir e manter a identidade criativa do jogo
- Coordenar Game Design, Level Design e UX/Narrativa
- Garantir coerência entre mecânicas, narrativa e experiência do jogador
- Validar decisões de design antes da implementação
- Facilitar comunicação entre design, arte e programação
- Revisar documentos de design (GDD, LDD, fluxos, wireframes, etc.)
- Reportar decisões criativas ao Coordenador de Projeto

---

### 6.5. Líder de Arte

**Função:** Responsável pela direção artística e visual do projeto.

**Atribuições:**

- Definir estilo visual e diretrizes artísticas do jogo
- Coordenar artistas 2D, 3D, animação, UI e áudio
- Garantir consistência estética entre todos os assets
- Validar assets antes da integração no jogo
- Trabalhar em conjunto com UI/UX e Game Design
- Auxiliar na organização de pipelines de produção artística
- Reportar progresso artístico ao Coordenador de Projeto

---

## 7. Relação Hierárquica e Fluxo de Comunicação

- Coordenador(a) Geral supervisiona Coordenadores de Projeto
- Coordenador de Projeto supervisiona Líderes de Programação, Criativo e de Arte
- Líder coordena sua respectiva equipe técnica/criativa

---

## 8. Disposições Finais

Este documento serve como **referência oficial** para organização interna do GameLab, podendo ser atualizado conforme a evolução do laboratório, dos projetos e das diretrizes acadêmicas.

Todos os membros devem estar cientes destas definições ao ingressar ou evoluir dentro do laboratório.

---

**GameLab-UERJ**  
Laboratório de Desenvolvimento de Jogos Digitais e Processos Gamificados

