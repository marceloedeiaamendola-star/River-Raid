# RIVER RAID — MR@ Systems

Versão 1.0 — recriação independente inspirada no clássico River Raid (Atari 2600), de Carol Shaw / Activision.

## Jogar
Abra [index.html](./index.html) em um navegador moderno. O jogo não usa bibliotecas externas nem requer instalação. Publicado no GitHub Pages, pode ser instalado como PWA em navegadores compatíveis.

## Controles
- **← / →** ou **A / D**: mover o avião.
- **↑ / W**: acelerar.
- **↓ / S**: reduzir a velocidade.
- **Espaço**: disparar.
- **P**: pausar/retomar.
- Celular: use os botões táteis na parte inferior.

## Regras e recursos da versão 1.1
- Quatro aviões no total no início (um ativo e três reservas); avião extra a cada 10.000 pontos, até dez aviões totais.
- Pontuação clássica: navio-tanque 30, helicóptero 60, depósito FUEL 80, jato 100 e ponte 500 pontos.
- Depósitos ficam progressivamente mais raros a cada setor.
- Pontes aparecem ao fim de cada setor; destruir a ponte concede 500 pontos e estabelece o próximo checkpoint.
- Colisões preservam o combustível restante; esgotar o combustível consome um avião e inicia o próximo com tanque cheio.

## Recursos da versão 1.0
- Rio com percurso variável, margens e canais estreitos.
- Avião do jogador, barcos, helicópteros, jatos, depósitos de combustível e pontes.
- Disparo, colisões, explosões, pontuação, recorde local e três aviões.
- Combustível consumido durante o voo; reabastecimento nos depósitos.
- Controles por teclado e toque, áudio sintetizado e layout responsivo.
- PWA com cache offline.

## Áudio
O River Raid original não tinha música de fundo. A identidade sonora era formada pelo ruído variável do motor, tiros, explosões, alerta de combustível baixo e sinal sonoro de reabastecimento. Nesta recriação, os efeitos são sintetizados em tempo real com Web Audio API, em vez de copiar gravações ou amostras protegidas.

## Publicação
O workflow em `.github/workflows/deploy-pages.yml` publica automaticamente a raiz do repositório no GitHub Pages a cada atualização da branch `main`. Em **Settings → Pages**, selecione **GitHub Actions** como fonte se necessário.

## Identidade
Ícone vetorial próprio em `icons/icon.svg`, inspirado na vista aérea do avião sobre o rio e na paleta do Atari. Marca: MR@ Systems.

Projeto independente, não afiliado à Atari ou à Activision. River Raid é uma marca associada aos seus respectivos titulares. Código e elementos gráficos desta implementação foram criados para este projeto.
