## Introdução ao Sistema de Batalha de Pokémon em Estilo Orientado a Objetos

A aula aborda a construção dos mecanismos de batalha do jogo Pokémon utilizando uma abordagem orientada a objetos. O palestrante justifica a escolha de exemplos mais robustos em vez de pequenos trechos isolados, visando ilustrar o panorama geral de princípios e padrões de design. O sistema modelado inspira-se em várias gerações de jogos Pokémon, extraindo e combinando detalhes para otimizar a discussão e a clareza.

A dinâmica básica do jogo envolve dois jogadores duelando. Cada jogador possui uma equipe de Pokémon e apenas um Pokémon ativo por vez. Em cada rodada, os jogadores escolhem um movimento simultaneamente, sem saber qual o oponente selecionou. Os movimentos são executados sequencialmente, alternando os papéis de atacante e defensor a cada turno, invertendo a direção do combate.

## Modelagem Básica: Battle e Battler

Para estruturar o sistema, introduzem-se conceitos fundamentais como a classe `Battle` (ou `Turn`) e a classe `Battler` (que representa um Pokémon participante da batalha). O `Battler` possui atributos como nome, elementos (tipos como elétrico, fogo ou grama) e pontos de vida (HP). Caso o HP chegue a zero, o Pokémon sofre desmaio (faint).

## O Conceito de Movimento (Move)

O foco principal reside na modelagem de movimentos (moves). A interface base é a `IMove`, que estipula que qualquer movimento deve possuir um método de execução:

$$\text{execute}(\text{battle}) \to \text{void}$$

Isso significa que um movimento opera de forma a mutar o estado de uma `Battle` (ou turno). A hierarquia de classes de movimentos utiliza decoradores para adicionar restrições sem incorrer em duplicação excessiva de código:

*   **`Move` (Subtipo base):** Contém nome, elemento e um objeto de tentativa (`IAttempt`).
*   **`WithPrecondition`:** Adiciona uma condição baseada no estado da `Battle` (`ICondition<Battle>`).
*   **`WithApplicability`:** Adiciona uma condição baseada no `Battler` (`ICondition<Battler>`).

## Condições e Pré-condições

A separação entre condições de aplicabilidade e pré-condições reflete o comportamento dos jogos originais, onde falhas em pré-condições geram mensagens específicas informando que o movimento falhou devido a incompatibilidades de elementos ou estados, enquanto falhas em aplicabilidade tratam de restrições intrínsecas do combatente.

Matematicamente, uma condição é um predicado que mapeia um tipo para um valor booleano, podendo incorporar probabilidades:

$$\text{ICondition}\langle T \rangle : T \to \text{Boolean}$$

## Tentativas (Attempts) e Execução

A execução de um movimento é decomposta em tentativas (`IAttempt`). Um movimento possui uma tentativa associada, que encapsula a lógica de realizar uma ação. O sistema emprega combinadores para estruturar lógicas complexas de forma modular.

Os combinadores fundamentais para condições e tentativas incluem operadores lógicos como E (`And`), OU (`Or`) e NÃO (`Not`), permitindo a composição de regras complexas a partir de primitivas simples:

$$\text{And}(C_1, C_2) = C_1(t) \land C_2(t)$$

A resolução de um movimento utiliza o conceito de `ITarget` para selecionar o atacante ou o defensor no contexto da batalha, aplicando o efeito correspondente caso a condição seja satisfeita.

## Efeitos (Effects)

A modelagem de efeitos (`IEffect`) descreve as consequências da execução de um movimento sobre o estado da batalha. Um efeito aplica mutações ou calcula danos com base em atributos estatísticos dos combatentes e tipos de ataques.

*   **Efeito de acerto/erro:** Depende de condições estocásticas (probabilidades de sucesso).
*   **Efeito de dano:** Calculado com base no nível do atacante, nível do defensor, estatísticas de ataque/defesa e tipos de elementos envolvidos.

A aplicação de múltiplos efeitos é gerenciada por estruturas de combinação (como sequências de efeitos), garantindo flexibilidade na modelagem de ataques complexos (como o *Triple Kick*, que executa múltiplos hits com acurácias independentes).

## Considerações Finais sobre Extensibilidade

A arquitetura apresentada prioriza a composicionalidade e a manutenibilidade, evitando a explosão combinatória de subclasses através do uso de decoradores e combinadores. Isso permite que novos tipos de movimentos e interações sejam introduzidos de maneira limpa e consistente com os princípios de orientação a objetos.

## Mecânica de Dano Baseada em Fórmulas e Número I

A aula aborda a implementação de golpes complexos em Pokémon utilizando orientação a objetos e o conceito de 'i number' para o cálculo dinâmico de dano. Quando um movimento como 'triple kick' acerta múltiplos ataques, cada acerto aplica um dano calculado de acordo com uma fórmula específica. O 'i number' atua como uma camada de indireção que permite determinar o valor do dano durante o contexto da batalha, podendo ser um número fixo, randômico (através de subtipos como 'between' e 'weighted') ou derivado do estado da batalha (como HP máximo, HP atual, nível ou último dano causado). Combinação de números é feita através de combinadores como produto, soma e quociente.

## Subtipos de Efeitos e Modificadores de Estatísticas

Além do dano por fórmula, os movimentos podem aplicar diversos efeitos secundários aos alvos. Entre os efeitos discutidos estão o dano direto (que ignora cálculos de fórmula e elementos), o desmaio (faint), o nocaute em um golpe (one-hit knockout), a restauração de HP baseada em porcentagem, a drenagem de HP do oponente e a aplicação de paralisia ou alterações nas estatísticas de ataque e defesa dos battlers. Cada efeito é modelado para interagir diretamente com o contexto da batalha e as habilidades envolvidas.

## Movimentos Compostos e Cadeias de Tentativas

Golpes especiais utilizam estruturas de repetição e condições complexas. O movimento 'triple kick' é modelado através de uma 'cascade' de tentativas, onde o número de acertos é determinado por um 'i number' dinâmico, aplicando animações e danos incrementais a cada acerto. O movimento 'jump_kick' demonstra a possibilidade de falha com efeitos distintos para acerto e erro. Movimentos de status como 'thunderwave' utilizam pré-condições e aplicabilidades baseadas em elementos e estados (como verificar se o alvo está paralisado ou se é do tipo terra), impedindo a execução caso as condições não sejam atendidas.

## Arquitetura de Acerto, Erro e Danos Críticos

O sistema gerencia os resultados de acerto e erro através de animações e probabilidades específicas (como 95% de chance de acerto). Efeitos de 'on hit' e 'on miss' executam cadeias de ações sequenciais ou condicionais. O tratamento de dano de colisão, dano crítico ou falhas garante que modificadores baseados em tipo, nível e estatísticas sejam aplicados de maneira consistente e extensível, permitindo a criação de uma linguagem de programação interna para modelar a lógica de combate de forma robusta.