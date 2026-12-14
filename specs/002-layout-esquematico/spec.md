# Feature Specification: Desenho esquemático de circuitos

**Feature Branch**: `dev`

**Created**: 2026-12-14

**Status**: Draft

**Input**: O usuário quer circuitos com aparência próxima à referência enviada: componentes alinhados em um esquema legível, fios horizontais e verticais, rótulos claros e conexões elétricas fiéis ao desenho.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Montar fios com traçado convencional (Priority: P1)

Ao ligar dois terminais que não estão alinhados, o estudante vê um caminho formado por segmentos horizontais e verticais. O desenho deixa evidente onde cada fio passa.

**Why this priority**: As diagonais atuais são a principal diferença entre os circuitos montados e a referência.

**Independent Test**: Montar uma fonte e dois resistores em posições diferentes, ligar seus terminais e conferir o desenho e os resultados da análise.

**Acceptance Scenarios**:

1. **Given** dois terminais desalinhados, **When** o estudante os conecta, **Then** o fio aparece apenas com trechos horizontais e verticais e continua ligando os mesmos terminais.
2. **Given** dois terminais alinhados, **When** o estudante os conecta, **Then** o fio aparece como um único trecho reto.
3. **Given** dois fios que se cruzam, **When** o estudante analisa o circuito sem criar uma junção, **Then** o cruzamento continua sem conexão elétrica.

---

### User Story 2 - Ajustar a disposição sem perder o circuito (Priority: P2)

O estudante move ou gira componentes para formar linhas e colunas legíveis, e os fios acompanham as novas posições. Circuitos salvos e compartilhados continuam representando a mesma rede elétrica.

**Why this priority**: A legibilidade depende de reorganizar o circuito depois de montá-lo, inclusive em rascunhos existentes.

**Independent Test**: Mover e girar um componente conectado, reabrir o rascunho e conferir os pontos conectados, o desenho e o resultado calculado.

**Acceptance Scenarios**:

1. **Given** um componente conectado, **When** ele é movido ou girado, **Then** cada fio permanece preso ao terminal original e seu percurso continua horizontal/vertical.
2. **Given** um circuito salvo antes desta mudança, **When** ele é reaberto, **Then** permanece editável, mantém a mesma conectividade e mostra conexões legíveis.
3. **Given** um circuito compartilhado, **When** o destinatário abre o link, **Then** vê a mesma conectividade e pode inspecionar os mesmos componentes e nós.

---

### User Story 3 - Aprender com exemplos bem apresentados (Priority: P3)

Os exemplos prontos mostram fonte, resistores, terra e pontos de ligação em posições que permitam reconhecer rapidamente série, divisor de tensão e paralelo.

**Why this priority**: Os exemplos são o primeiro contato de muitos estudantes com o simulador.

**Independent Test**: Abrir os três exemplos e conferir traçado, rótulos, polaridades, conexões e resultados conhecidos.

**Acceptance Scenarios**:

1. **Given** qualquer um dos três exemplos, **When** ele é aberto, **Then** os fios usam apenas direções horizontal/vertical e não passam pelo corpo de componentes sem conexão.
2. **Given** o divisor de tensão, **When** ele é analisado, **Then** os valores de tensão, corrente e potência permanecem os mesmos de antes da mudança visual.

### Edge Cases

- Terminais próximos, no mesmo eixo ou em lados opostos devem produzir um percurso legível sem trechos de comprimento zero.
- Um fio não deve parecer conectado a um terminal ou junção pelo qual apenas passa.
- Cruzamentos sem junção e junções explícitas precisam continuar visualmente distintos.
- Ao mover um componente sobre um fio ou outro componente, a aplicação deve preservar a rede elétrica e deixar os elementos selecionáveis para correção manual.
- Rascunhos e links anteriores com pontos de dobra devem continuar abrindo sem perda de conexões.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A aplicação DEVE desenhar cada conexão com segmentos horizontais e verticais entre seus pontos de ligação, inclusive quando os pontos forem movidos.
- **FR-002**: A aplicação DEVE preservar os terminais, terras e junções associados a cada fio ao alterar apenas sua apresentação ou posição.
- **FR-003**: A aplicação DEVE manter cruzamentos sem junção eletricamente separados e marcar visualmente somente as junções explícitas.
- **FR-004**: O estudante DEVE poder mover e girar componentes conectados sem recriar fios; a nova posição DEVE atualizar o percurso exibido.
- **FR-005**: Circuitos salvos e links existentes DEVEM continuar válidos e manter a mesma conectividade após a mudança.
- **FR-006**: Os três exemplos prontos DEVEM apresentar disposição esquemática legível, sem fios diagonais nem fios atravessando símbolos sem conexão.
- **FR-007**: Rótulos, valores, polaridades e terminais DEVEM permanecer identificáveis nos exemplos e durante a edição normal, sem sobreposição entre o rótulo de um componente e seu símbolo.
- **FR-008**: Mudanças no percurso visual dos fios NÃO DEVEM alterar os resultados de tensão, corrente e potência de um circuito eletricamente idêntico.

### Key Entities

- **Componente**: Resistor ou fonte com posição, orientação, rótulo, valor e terminais identificados.
- **Conexão**: Fio entre dois pontos elétricos, apresentado como percurso no esquema.
- **Junção**: Ponto explícito que une conexões; um cruzamento comum não é junção.
- **Circuito**: Conjunto de componentes, terras, junções e conexões que pode ser salvo ou compartilhado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Em 100% das conexões criadas ou movidas nos cenários de aceite, cada trecho visível é horizontal ou vertical.
- **SC-002**: Os três exemplos podem ser reconhecidos como circuito simples, divisor de tensão e paralelo por pelo menos 4 de 5 pessoas em uma revisão visual sem consultar seus títulos.
- **SC-003**: Em 100% dos circuitos de referência e rascunhos de teste, a conectividade e os resultados numéricos antes e depois da reorganização visual são iguais.
- **SC-004**: Uma pessoa consegue montar e analisar o divisor de tensão usando fios ortogonais em até 3 minutos, sem precisar refazer conexões após mover um componente.

## Assumptions

- A imagem de referência orienta a organização geométrica; setas de corrente, novas convenções de símbolo e novos tipos de componente não fazem parte desta entrega.
- O posicionamento dos componentes continua sob controle do estudante; a aplicação organiza o percurso dos fios e melhora os exemplos, sem reposicionar automaticamente todo circuito.
- Circuitos antigos podem ser apresentados com novo traçado sem mudar os pontos elétricos salvos.
- O escopo elétrico permanece limitado aos componentes e análises já suportados.
