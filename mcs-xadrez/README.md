# MCS Xadrez

Xadrez em BASIC para o CCE MC-1000 com a ROM MC-1000A, em modo
gráfico CG6 (128×192, 4 cores). Você joga de brancas contra o
computador, de pretas. O tabuleiro ocupa a esquerda da tela e o
painel à direita mostra a vez, a casa do cursor, os controles e as
mensagens da partida (último lance do computador, `XEQUE`, `MATE`,
`EMPATE`, `PENSANDO`, `ILEGAL`, `PROMOCAO`).

![Tela do MCS Xadrez](mcs-xadrez-tela.png)

Preparado por Marcelo Coelho Silva.

## Como carregar

Monte a fita `mcs-xadrez.wav` (ou o `.cas`, no emulador), rebobine
e digite:

```
LOAD XADRE
```

Aperte o Play, espere o `OK` e digite `RUN`. A tela de instruções
pede RETURN para começar; o desenho inicial do tabuleiro demora
(veja os tempos medidos abaixo), depois o cursor aparece em E2.

Esta versão roda só com os comandos residentes da ROM A atual
(`GR6`, `COLOR2`, `INKEY$`, `BEEP`, `NOBEEP`, além dos comandos
originais do BASIC), sem payload de fita: nada de `CLEAR2`/`COLUMN`.
Uma versão futura, quando sair a release final da ROM A, será
refeita aproveitando os novos recursos gráficos do BASIC com o
payload TXPRN.

## Controles

- `W` `A` `S` `D` — move o cursor (moldura laranja). Maiúsculas e
  minúsculas funcionam.
- `RETURN` — seleciona a peça sob o cursor; os destinos legais
  ganham um ponto laranja no centro da casa. `RETURN` de novo na
  mesma peça cancela; selecionar outra peça sua troca a seleção;
  `RETURN` num destino legal joga o lance. Destino ilegal mostra
  `ILEGAL` e mantém a seleção.
- Promoção: quando um peão seu chega à última fileira, o painel
  pede `PROMOCAO` e você escolhe `D` (dama), `T` (torre), `B`
  (bispo) ou `C` (cavalo) — ou `1`–`4`, na mesma ordem.
- `N` — novo jogo.
- `Q` — sai, voltando ao modo texto.

Toque nas teclas, sem segurar: tecla segurada repete a leitura e
ainda desacelera o BASIC, inclusive enquanto o computador pensa.
Tecla apertada durante um redesenho pode se perder; aperte de novo.

## Regras

Lances legais completos: movimentos e capturas de todas as peças,
roque (com as casas de passagem livres de ataque), en passant,
promoção nas quatro peças, xeque, xeque-mate e afogamento
(empate). É proibido deixar o próprio rei em xeque — peças
cravadas só andam ao longo do cravo. Empate pela regra dos 50
lances está incluído.

Limites declarados:

- O motor do computador é simples, como cabe num BASIC interpretado:
  ele avalia cada lance legal das pretas por material e posição
  (avanço de peão, centro, rei afastado do centro), penaliza deixar
  a peça movida capturável, dá bônus por roque e soma
  uma pequena aleatoriedade para não repetir sempre o mesmo jogo.
  Não há busca em profundidade: ele não enxerga combinações de
  vários lances. Promove normalmente a dama.
- Empate por material insuficiente e por repetição de posição não
  estão incluídos.
- A geração de lances guarda no máximo 80 lances pseudo-legais por
  vez, teto acima do que aparece em posições normais de partida.

## Tempos medidos

Medidos em emulador, com a ROM A vigente, em tempo emulado da
máquina (o hardware real anda no mesmo ritmo):

- Desenho inicial completo + geração dos lances das brancas:
  cerca de 2 minutos. É o preço de desenhar tabuleiro, peças e
  painel segmento a segmento em BASIC interpretado; acontece uma
  vez por partida (e a cada `N`).
- Lance do computador na abertura (gerar os lances das pretas,
  avaliar todos, jogar, redesenhar e gerar os seus lances):
  cerca de 1 minuto. Posições com mais peças e mais lances
  demoram mais; finais, menos.
- Mover o cursor e redesenhar uma casa: poucos segundos.

## Arquivos

- `mcs-xadrez.bas` — listagem fonte em BASIC (ASCII, sem acentos).
- `mcs-xadrez.txt` — a mesma listagem, em TXT para leitura.
- `mcs-xadrez-tela.png` — imagem da tela do jogo (renderização do
  emulador, com o peão de E2 selecionado e os destinos marcados).
- `mcs-xadrez.wav` / `mcs-xadrez.cas` — fita para carregar com
  `LOAD XADRE` (velocidade normal).
- `mcs-xadrez.zip` — pacote com todos os arquivos acima.

O programa tokenizado ocupa cerca de 11,7 KB dos 16 KB da máquina;
o restante é variáveis, tabuleiro, listas de lances e pilha.
