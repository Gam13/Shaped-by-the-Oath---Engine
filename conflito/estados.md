---
layout: default
title: Estados Físicos e Condições
parent: Conflitos
nav_order: 1
---

# Estados Físicos e Condições

Não existe pontuação de vida. O corpo tem **estados**, e um golpe que acerta troca o estado.

- **Turno** é a vez de um personagem agir (**1 Ação + 1 Movimento**).
- **Rodada** é o conjunto de todos os turnos dos jogadores e de todos os intervalos do narrador. Relógios que correm "por rodada" avançam **1 segmento no fim dela**, mesmo para quem não tem turno (como um personagem Inconsciente).

**Progressão dos estados:**

`Saudável → Brigando → Ferido → Inconsciente → Morrendo`

---

## Brigando (golpe desarmado, Contusão)

- Liga um **Relógio de Briga** de **Vigor + 1** segmentos. Ele avança **1** a cada golpe recebido.
- Quando enche, o personagem testa **Vontade + Vigor** contra o **Ataque** do agressor:
  - **Falha:** fica **Inconsciente** (nocaute).
  - **Sucesso:** sai de Brigando, entra em **Concussão** e recebe **Atordoado**.

---

## Ferido (golpe armado, Ferimento, ou fim de Brigando)

- Liga um **Relógio de Ferimento** de **3 + Vigor** segmentos. Quando enche, o personagem fica **Inconsciente**.
- Pode coexistir com **Atordoado**. A causa define como o relógio avança, além de **1 segmento** por novo golpe recebido:
  - **Sangrando:** avança **1 por rodada**, mesmo que o personagem não aja, e **1 a mais** em cada rodada em que ele faz esforço. Para com pressão e primeiros socorros.
  - **Concussão:** avança **1 a cada esforço intenso**. Para com repouso.
- **Esforço** é qualquer teste físico ou Movimento além de andar.
- **Ferido** só acaba com **tratamento profissional**, e esse tratamento **não pode ser feito durante um combate**.

---

## Inconsciente

- O personagem não age e não tem turno. O narrador decide:
  - **Estável:** corre só o Relógio de Despertar, e pode haver sequelas.
  - **Morrendo:** relógio de **3 segmentos**, avança **1 por rodada em combate** ou **1 por cena fora dele**. Zerar é **morte**.
- Contra um alvo inconsciente não há teste: um golpe com intenção letal o deixa **Morrendo**, e um golpe desarmado não tem efeito adicional.

---

## Relógio de Despertar

Todo personagem Inconsciente tem um **Relógio de Despertar** de até **6 segmentos**. Ao cair, o jogador faz um teste de **Vigor + Vontade (CD 7)**, e cada sucesso já preenche **1 segmento**. Depois:

- A cada rodada, o relógio avança **1 segmento**.
- A cada rodada, o jogador também pode testar **Vigor + Vontade**, uma vez, para avançar **1 segmento extra**, se tiver sucesso.
- Ao completar o relógio, o personagem acorda, ainda com as condições que tinha (Ferido, por exemplo).

> Um personagem **Morrendo** só começa a acordar depois de **estabilizado** (veja [Tratamento](#tratamento)): enquanto estiver Morrendo, corre apenas o relógio de morte.

---

## Tratamento

Um aliado pode gastar a **Ação** para estabilizar com **Vigor + Intelecto**.

- Contra **Morrendo:** **1 sucesso** reduz o relógio de morte em **1 segmento**, e **2 sucessos** estabilizam.
- **Ferido** só acaba com tratamento profissional, e esse tratamento não pode ser feito durante um combate.

---

## Condições e pares enfraquecidos

Cada condição **reduz em 1 dado** de cada teste, por cada um dos dois atributos ligados a ela:

- Um teste que use os **dois atributos** perde **2 dados**.
- Um teste que use **só um** perde **1 dado**.
- Um teste que **não use nenhum** não perde nada.

As reduções **acumulam** entre condições, e a reserva pode cair a **0 ou menos** (veja [Reserva esgotada]({{ '/mecanicas/testes/#reserva-esgotada' | relative_url }})).

| Condição | Atributos reduzidos | Como surge |
| --- | --- | --- |
| **Abalado** | Vontade e Intelecto | Stress na metade do relógio ou mais (arredondando para cima); as mãos tremem |
| **Atordoado** | Intelecto e Destreza | Tonto, sem foco nem equilíbrio; golpe de Contusão |
| **Envenenado** | Destreza e Vigor | O corpo falha e os movimentos pioram |
| **Amaldiçoado** | Tudo | Algo definha em você |
