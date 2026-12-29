# Travessia Mortal

![Cenário do rio ao entardecer](capa.svg)

**▶ Jogar:** https://labs.google.com/pillowfort/g/4ab895cd-84e3-4255-9b8e-eac4eb0a9d35

Versão refeita no Pillowfort (Google Labs) do meu projeto anterior
**Apóstolos e Canibais**, o clássico problema de travessia do rio.

## A história
Um grupo missionário naufragou numa ilha tropical ao entardecer. A única chance
de resgate espera do outro lado do rio — mas a travessia é feita em trégua com
piratas, e a trégua só se sustenta enquanto os apóstolos não ficarem em minoria
em nenhuma margem.

## Como joga
- Apóstolos Mateus, Lucas e João × piratas Barba-Roxa, Vespera e Tico.
- Canoa para 2 pessoas, nunca atravessa vazia.
- Se piratas ficarem em maioria com apóstolos numa margem, é emboscada.
- 3 vidas, HUD com tempo, cliques, travessias e vidas.
- Minigame de equilíbrio durante a travessia e dica com solver (usar a dica custa no perfil).
- Modo Tempestade desbloqueável, medalhas e avaliação final do estilo de liderança
  na partida — leitura lúdica, sem validade psicométrica.

## O que mudou em relação ao original
O original era uma página web simples focada na regra lógica. Nesta versão:
narrativa em 3 capítulos, personagens animados embarcando e desembarcando,
cenário pixel-art, trilha e efeitos sonoros, pressão de tempo e leitura do
comportamento de quem joga (voltas atrás, situações de risco, uso de dica).

## Aprendizado de gestão
O problema nunca foi só "achar a sequência certa". É decidir sob restrição,
com risco visível e custo para pedir ajuda — o mesmo desenho de uma operação
com capacidade limitada e margem de erro pequena.

## Rodando o código
Projeto **Godot 4.5** (1280×720). Abra `project.godot` no Godot e rode a cena
principal `scenes/intro.tscn`. O ZIP exportado não traz versão web jogável;
para jogar sem instalar, use o link acima.

## Créditos e licenças
Gerado e iterado no Pillowfort a partir de projeto meu. Fontes e assets de
terceiros seguem `LICENSES.txt` do pacote exportado.
