---
name: direcao-animacao
description: Dirigir animação antes de gerar — movimento, luz, câmera e som decididos antes do primeiro quadro. Princípios de direção em síntese própria + os 12 princípios clássicos de Frank Thomas e Ollie Johnston, The Illusion of Life (1981), com aplicação prática em prompt, keyframe e edição. Usar em qualquer vídeo animado, reel com movimento ou cena gerada por IA.
---

# Direção de animação — dirigir antes de gerar

Síntese própria de princípios de direção de animação, sem copiar texto de
nenhuma obra. A ideia central nasceu de um aprendizado simples: animação
gerada sem direção sai genérica; animação dirigida plano a plano ganha peso,
ritmo e intenção.

## A regra central

**Animação se dirige antes de gerar.** Movimento, luz, câmera e som são
decididos por escrito antes do primeiro quadro. Quem pede "uma cena épica"
para uma IA recebe média estatística; quem dirige cada plano recebe uma cena.

Antes de gerar qualquer clipe, preencha a ficha do plano:

1. **Ação** — o que acontece, em verbo concreto, com começo, meio e fim.
2. **Movimento** — trajetória, velocidade variável, onde acelera, onde segura.
3. **Câmera** — posição, lente, movimento, duração, o que ela revela/esconde.
4. **Luz** — ponto dominante, direção, cor, o que fica em sombra.
5. **Som** — impacto, ambiente, silêncio, música; som é metade da experiência.
6. **Pose-chave** — o quadro que, congelado, conta o plano inteiro.

Sem ficha, não gere. Ficha vaga = resultado vago.

## Troque adjetivo por decisão

Adjetivo não dirige nada: "épico", "dinâmico", "cinematográfico" e "fluido"
são desejos, não instruções. Troque cada adjetivo por uma decisão verificável:

- "épico" → câmera baixa olhando para cima, contraluz, plano aberto antes do close.
- "rápido" → corte a cada 0,8s, borrão de velocidade, linhas radiais.
- "impactante" → antecipação curta, impacto em 2 quadros, shake de 4px, som grave seco.
- "suave" → ease-in-out longo, sem corte, câmera deslizando.

Se não dá para conferir no quadro, não é decisão, é adjetivo.

## Movimento nunca é velocidade constante

Movimento em velocidade constante parece robô e denuncia geração barata.

- **Ease-in**: começa devagar, acelera (queda, arrancada, golpe ganhando força).
- **Ease-out**: chega rápido, desacelera (pouso, câmera parando no rosto).
- **Segurar (hold)**: parar de propósito cria tensão e deixa o olho ler a pose.
- **Aceleração no impacto**: o golpe é lento na preparação e rápido no contato.

Em edição: curva de velocidade no zoom/pan, nunca linear. Em prompt:
descreva a curva ("starts slow, accelerates sharply, stops dead on impact").

## Antecipação

Antes da ação principal, um movimento contrário pequeno prepara o olho e vende
a força: recua antes do salto, abaixa antes de levantar, puxa o braço antes
do golpe, inspira antes de gritar.

Sem antecipação, o movimento parece teleportado. Com antecipação, o público
sente o peso antes de ele acontecer. Reserve 0,2–0,4s de recuo ou
carregamento antes de cada ação grande.

## Follow-through (continuidade)

O corpo para, as partes soltas continuam: penas, cabelo, capa, poeira e
faíscas seguem o movimento e assentam depois. É o que separa objeto vivo de
bloco rígido.

Na prática: após o impacto, deixe 0,3–0,6s de assentamento (poeira baixando,
capa balançando, energia dissipando) antes do próximo corte. Cortar no
impacto exato mata a sensação de peso.

## Luz com ponto dominante

Uma fonte manda na cena; as outras servem. Decida antes: de onde vem a luz
principal, que cor ela tem, o que ela recorta e o que ela esconde.

- Contraluz dourado = silhueta, drama, pôr do sol.
- Luz lateral dura = volume, tensão, metade do rosto em sombra.
- Luz de baixo = ameaça. Luz de cima difusa = calma.

Misturar fontes sem hierarquia achata a cena. Em keyframes gerados, trave a
mesma luz dominante em todos os planos da sequência.

## Câmera como decisão prévia

Câmera não é "gravar a cena"; é escolher o que o público sente. Decida por
plano, antes de gerar:

- **Distância**: plano aberto (contexto/escala), médio (ação), close (emoção),
  extremo close (detalhe decisivo).
- **Ângulo**: baixo = poder; alto = vulnerabilidade; nível dos olhos =
  igualdade/confronto.
- **Movimento**: push-in (tensão crescente), pull-back (revelação/escala),
  pan/whip (velocidade), shake só no impacto, câmera parada = confiança.
- **Duração**: plano longo = tensão; plano curto = caos/velocidade. Ritmo de
  escalada: comece lento, encurte os planos até o clímax.

Zoom lento em imagem parada não é câmera de cinema; é slide. Se só há
keyframe, varie distância/ângulo entre planos e corte seco.

## Som é metade da experiência

Vídeo sem desenho de som parece mudo mesmo com música. Desenhe antes:

- **Impacto**: grave seco no contato, não antes nem depois.
- **Whoosh**: acompanha a velocidade, sobe com a aceleração.
- **Ambiente**: vento, poeira, eco do espaço — situa a cena.
- **Silêncio**: 0,3s de silêncio antes do clímax multiplica o impacto.
- **Música**: pulso que acelera com a escalada; nunca competindo com o impacto.

Confira a sincronia som-imagem quadro a quadro no controle de qualidade.

---

# Os 12 princípios clássicos da animação

Frank Thomas e Ollie Johnston, *The Illusion of Life* (1981). Resumo em
síntese própria, com aplicação prática em prompt/keyframe e edição.

## 1. Squash and stretch (amassar e esticar)
O volume se deforma com a força, sem perder massa: a bola achata no impacto,
o corpo estica na arrancada. Vende peso e elasticidade.
- Prompt/keyframe: peça a pose deformada no contato ("body compressed on
  impact, stretched in motion").
- Edição: escala não uniforme breve (2–4 quadros) no impacto.

## 2. Anticipation (antecipação)
Preparação contrária antes da ação principal (ver seção própria acima). Sem
ela, a ação parece mágica sem peso.
- Prática: toda ação grande ganha 0,2–0,4s de recuo ou carregamento.

## 3. Staging (encenação)
A ideia do plano precisa ser lida num relance: silhueta clara, um foco por
vez, fundo que não compete. Se o olho não sabe para onde olhar, o plano falhou.
- Prática: congele o quadro; se não entende em 1s, simplifique fundo/pose/luz.

## 4. Straight ahead × pose to pose
Animar direto (fluidez, surpresa, caos) ou por poses-chave (controle,
clareza, coreografia). Cenas coreografadas pedem pose to pose: poses
decisivas primeiro, transição depois.
- Prática: gere poses-chave fortes e corte entre elas com efeitos, em vez de
  fingir fluidez; ou use primeiro e último quadro como poses dirigidas.

## 5. Follow through and overlapping action
Partes soltas continuam depois que o corpo para; partes do corpo se movem em
tempos diferentes (ver seção própria).
- Prática: cabelo/capa/poeira assentando após o impacto; braço atrasado em
  relação ao tronco.

## 6. Slow in and slow out (ease-in/ease-out)
O movimento acelera e desacelera; velocidade constante é robótica (ver seção
própria).
- Prática: curvas de velocidade em tudo — câmera, personagem, efeito, texto.

## 7. Arcs (arcos)
Movimento vivo segue arco, não linha reta: braço, cabeça, projétil e câmera
descrevem curvas. Reta = máquina.
- Prompt: "swinging in a wide arc". Edição: trajetória curva no pan/zoom
  quando possível.

## 8. Secondary action (ação secundária)
Ação de apoio que reforça a principal sem roubar o foco: expressão enquanto
corre, poeira enquanto pousa, faísca enquanto bloqueia.
- Prática: uma ação secundária por plano, subordinada; duas competindo viram
  ruído.

## 9. Timing (tempo)
A quantidade de quadros por ação define peso, humor e intenção: rápido =
leve/urgente, lento = pesado/solene. Timing é atuação.
- Prática: impacto em poucos quadros, preparação mais longa, hold após o
  clímax. Ritmo de escalada encurtando os planos.

## 10. Exaggeration (exagero)
Empurre pose, expressão e efeito além do real, mantendo a verdade da ação.
- Prática: se a pose parece "correta mas sem graça", exagere 20% antes de
  gerar de novo.

## 11. Solid drawing (desenho sólido)
Volume, peso e anatomia consistentes mesmo em 2D: o personagem não derrete
entre planos, a proporção se mantém, a luz modela a forma.
- Prática: trave design/proporção/luz entre keyframes; descarte quadro com
  anatomia quebrada, mesmo bonito.

## 12. Appeal (apelo)
Personagem e cena precisam prender o olho: silhueta reconhecível, design
limpo, carisma visual. Não é "bonito", é magnético e legível.
- Prática: a silhueta em preto ainda identifica quem é; se não, redesenhe
  pose/contraste.

---

## Checklist antes de entregar (QC de direção)

1. Ficha de cada plano preenchida antes de gerar?
2. Nenhum adjetivo sem decisão correspondente?
3. Nenhum movimento em velocidade constante?
4. Toda ação grande tem antecipação e follow-through?
5. Luz dominante única e consistente na sequência?
6. Câmera variando distância/ângulo com intenção, sem zoom-slide?
7. Som desenhado e sincronizado, com silêncio usado de propósito?
8. Congelando os quadros: o staging lê em 1s, a silhueta identifica, a
   anatomia está sólida?
9. O ritmo escala até o clímax e respira depois?
10. Comparação lado a lado com a referência escolhida; se ficar diferente,
    refazer antes de mostrar.

## Limites honestos

- Keyframe + edição alcança staging, timing, câmera, luz, som e poses-chave.
  Não alcança movimento contínuo de personagem nem deformação fluida quadro a
  quadro.
- Ferramentas de vídeo por IA alcançam movimento contínuo a partir de
  poses-chave dirigidas, mas consomem créditos e têm custo; dirija as poses
  antes de gastar geração.
- Respeite licenças: não baixe arte oficial de franquias nem use material com
  licença restritiva em peça comercial; prefira personagem gerado em estilo
  próprio e material livre ou autoral.
