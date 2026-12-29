# Espresso Nocturne

![Tela inicial da cafeteria noturna](capa.svg)

**▶ Jogar:** https://labs.google.com/pillowfort/g/ddfa37cd-a896-4f4b-8920-1c1a20026eeb

Versão refeita no Pillowfort (Google Labs) do meu simulador técnico de café
espresso em pixel art 16-bit, numa cafeteria intimista em noite chuvosa.

## Como joga
- Turno noturno com fila de clientes, pedidos e reputação.
- Receituário com 9 bebidas.
- Física de extração: moagem, torra, dose e temperatura afetam o resultado.
- Vaporização de leite para as bebidas com leite.
- Áudio lo-fi/ASMR e cena pixel-art com chuva na janela.

## O que mudou em relação ao original
O original já era pixel art 16-bit em página web. Nesta versão a cafeteria
ganhou turno completo: cliente entra, pede, espera e avalia — a técnica de
extração passou a conviver com pressão de fila, como numa bancada real.

## Aprendizado de gestão
As métricas da receita mostram como dados ligados aos fatos tornam o resultado
previsível, mas dificilmente 100% controlável. Qualidade sob demanda é isso:
padrão técnico, leitura do processo e ajuste fino turno a turno.

## Rodando o código
HTML + TypeScript, canvas 400×225. Abra `index.html` (usa `dist/bundle.js`);
o fonte fica em `src/`. Para jogar sem baixar nada, use o link acima.

## Créditos e licenças
Gerado e iterado no Pillowfort a partir de projeto meu. Licenças de terceiros
em `LICENSES.txt` do pacote exportado.
