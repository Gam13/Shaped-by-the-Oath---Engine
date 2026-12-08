---
layout: default
title: Combate
parent: Conflitos
nav_order: 2
---

# Combate

## Turnos alternados

O combate alterna **um jogador, uma ação do narrador, um jogador, uma ação do narrador**. Os jogadores escolhem entre si a ordem em que agem.

Se o narrador emboscou, ele abre a rodada, invertendo a ordem, e a sequência segue normalmente a partir daí. A emboscada **não dá penalidade numérica** aos testes.

- **Turno do jogador:** **1 Ação + 1 Movimento** (até 10 metros).
- **Turno do narrador:** o narrador tem **uma ação a cada intervalo**, ou seja, tantas por rodada quanto jogadores ativos (inconscientes não contam).
- **Humanos** agem uma vez por rodada cada. **Lendas** podem agir em todos os intervalos.
- **Bando:** um grupo de humanos age como uma criatura só, com **Ataque** igual ao do melhor membro, **+1 por membro extra** (máximo +2).

---

## Metas fixas: o jogador sempre rola

Todo ataque e toda defesa têm uma **meta de sucessos fixa**. O jogador sempre rola e precisa **igualar ou superar a meta**.

- **Jogador ataca:** rola o par apropriado contra a **Defesa** do alvo. Se igualar, acerta.
  - Corpo a corpo: **Vigor + Destreza** (CD 7).
  - À distância: **Destreza + Intelecto** (CD 7 de Próximo ou Longe, e CD 10 de Perto).
- **Jogador reage:** rola **Reagir (Destreza + Vontade)** contra o **Ataque** do atacante. Se não igualar, é atingido.
- **Humanos:** Ataque e Defesa de **1** (civil), **2** (treinado) ou **3** (perito).
- **Lendas:** Ataque e Defesa fixos na ficha, em geral **2**, e raramente **3 ou 4** (veja [Tamanhos de Lenda]({{ '/lendas/preparo/#tamanhos-de-lenda' | relative_url }})).

---

## Golpe Forte

Se o ataque **supera a Defesa em 2 ou mais**, ou se o jogador **fica 2 ou mais abaixo do Ataque ao reagir**, o golpe é **Forte**.

Um Golpe Forte de qualquer tipo faz o alvo **descer um estado a mais** (por exemplo, um **Letal Forte** deixa o alvo **Morrendo**).

Em **Contusão** isso é raro, mas possível: um **Contusão Forte** em quem está **Saudável** o deixa **Inconsciente**, e em quem já está **Brigando** o deixa **Morrendo** (uma queda, uma pancada na cabeça). Brigas raramente matam, mas podem.

---

## Reagir e Sobrecarga

**Reagir nunca custa Ação.** A CD inicial é **7**, mas sobe por **Sobrecarga**: cada ataque sofrido desde o seu último turno (acertando ou não) sobe a CD do próximo Reagir em um nível (**7 → 10 → 12**). O contador zera quando o jogador age.

Isso representa estar cercado, e não um castigo por defender bem. Emboscada não altera a CD do Reagir: ela só inverte a ordem dos turnos.

- **Postura Defensiva (Ação):** o jogador abre mão de atacar e ganha **+1 dado** em todos os Reagir até o próximo turno.
- **Limite por fonte:** uma mesma criatura não ataca o mesmo alvo mais de **2 vezes por rodada**, a menos que gaste **1 Pressão** por golpe extra. A Sobrecarga vem somando fontes diferentes, e o cerco é o que leva alguém à CD 12.

---

## Tipos de golpe

| Golpe | Exemplos | Efeito |
| --- | --- | --- |
| **Contusão** | soco, empurrão | **Saudável → Brigando**. Quando o Relógio de Briga enche, teste de **Vontade + Vigor**: falha leva a **Inconsciente** (nocaute, sem relógio de morte), sucesso leva a **Concussão** e **Atordoado**. Contra quem já está Ferido, avança o relógio em 1. |
| **Ferimento** | faca, tesoura, barra de ferro | **Saudável ou Brigando → Ferido (Sangrando)**. Contra quem já está Ferido, avança o relógio em 1, e ao encher leva a **Inconsciente**. |
| **Letal** | machado, arma de fogo, golpe de Lenda | **→ Inconsciente direto**. |

> Contra um alvo **inconsciente** não há teste: um golpe com intenção letal o deixa **Morrendo**, e um golpe desarmado não tem efeito adicional.

---

## Armas

Uma arma define o **tipo de golpe**, e **não dá dados nem muda a Defesa do alvo**. Quem sabe lutar rola o mesmo, e a diferença está no que acontece quando acerta.

| Categoria | Exemplos | Tipo de golpe | Observações |
| --- | --- | --- | --- |
| **Improvisada** | cadeira, régua, tesoura de aula | Contusão ou Ferimento se for cortante ou pontiaguda | Frágil |
| **Branca** | faca, barra de ferro, taco | Ferimento | — |
| **Pesada** | machado, facão grande | Letal | Pesada |
| **De fogo** | pistola, espingarda | Letal | Ruidosa, Munição |

### Propriedades e manobras

- **Alcance:** corpo a corpo (**Perto**) ou à distância (**Próximo** ou **Longe**, com Destreza + Intelecto).
- **Frágil:** quebra em um desastre, e fica inutilizável.
- **Pesada:** exige **Vigor 2 ou mais**, senão o ataque perde **1 dado**.
- **Ruidosa:** o disparo é ouvido na cena e nas cenas vizinhas.
- **Munição:** **3 cargas**. Cada ataque gasta 1, e recarregar gasta a **Ação**.
- **Desarmar:** gasta a **Ação** em **Criar vantagem** com **2 sucessos (CD 7)**, e o alvo pode gastar a Ação para impedir.
- **Pegar uma arma** do chão ou de um inimigo gasta o **Movimento**.

### Stress das armas Letais

Usar uma arma de golpe **Letal** (Pesada ou de Fogo) gera Stress, e matar alguém gera Stress com qualquer arma, ou sem ela:

- **Usar:** o jogador ganha **1 Stress** na primeira vez, em cada cena, em que usar uma arma Letal contra uma pessoa, pela possibilidade de matar.
- **Matar:** quando o jogador mata alguém, ele faz um teste de **Vontade + Vigor, CD 7, com 2 sucessos exigidos**. Se falhar, ganha **Stress igual à diferença** entre os sucessos exigidos e os obtidos.
  - O narrador pode reduzir para **1 sucesso** quando a morte foi defesa imediata do personagem ou de outra pessoa, e subir para **3 sucessos** quando a vítima estava indefesa ou era inocente.
  - **Desespero** vale nesse teste, como em qualquer outro.

---

## Quando não há Reagir comum

- **Ataque em área:** cada alvo reage, mas a meta cai em **1** (mínimo 1).
- **Alvo imobilizado ou inconsciente:** acerto automático.

---

## Outras ações

- **Ajudar:** gasta a **Ação** e dá **+1 dado** a um aliado na próxima rolagem dele.
- **Proteger:** gasta a **Ação**, e o protetor assume o **Reagir** de um aliado Perto, com os dados do protetor.
- **Criar vantagem:** gasta a **Ação**, teste **CD 7** com sucessos pela ambição (*jogar areia nos olhos*, 1; *bloquear a porta*, 2; *cortar o braço dele*, 3). O efeito é a mudança narrativa, mais **+1 dado** na próxima ação que a explore, **-1 na Defesa** do alvo no próximo ataque, ou **-1 no Ataque** do alvo no próximo golpe dele.

---

## Conflito entre jogadores

Quando um personagem ataca outro, não existe meta fixa, porque os dois lados são jogadores e os dois rolam:

1. O atacante rola normalmente (**CD 7**) e seus sucessos viram a meta de Ataque daquele golpe. Com **0 sucessos**, o golpe erra, sem Reagir.
2. O alvo faz **Reagir** contra essa meta, com Sobrecarga, Postura Defensiva, dados voláteis e Desespero como sempre. **Quem reage vence o empate.**
3. **Golpe Forte** segue a regra de sempre: o alvo fica **2 ou mais abaixo da meta**.

Entre dois personagens com 4 dados cada, o atacante acerta cerca de 36% das vezes no primeiro golpe. O defensor leva vantagem, mas a Sobrecarga e a Postura Defensiva mudam rápido esse equilíbrio.

- **Turnos:** Sem narrador no meio, os jogadores alternam entre si na ordem combinada. Se houver criaturas na cena, o intervalo do narrador continua entre os turnos normalmente. Terceiros podem Proteger, Ajudar e Criar vantagem como em qualquer combate.
- **Intenção:** Antes do golpe, o atacante declara o que quer: nocautear, ferir ou matar. Sem declaração, vale a intenção que combina com a arma. O tipo de golpe e as regras de Armas valem igual, e o teste de matar vale quando o golpe leva alguém à morte.
- **Morte entre jogadores:** Se um golpe levaria o alvo a **Morrendo**, o jogador do alvo escolhe: aceitar a morte do personagem como desfecho, ou ficar **Inconsciente Estável**. Isso protege a mesa sem tirar o peso do conflito.

---

## Distâncias

- **Perto:** até 3 m.
- **Próximo:** 4 a 10 m.
- **Longe:** acima de 10 m.
