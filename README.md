# World Game

Jogo pessoal ao estilo GeoGuessr: aparece um panorama do Google Street View e tens de adivinhar onde estás no mapa.

**Jogar:** https://jmfreitas.github.io/worldgame/

## Como funciona
- Modo **Mundo** ou desafio num **país** específico (~75 países com boa cobertura).
- Cada ronda: ponto aleatório (uniforme por área) dentro das fronteiras do país → Street View oficial Google mais próximo → validado (dentro do país, sem repetir).
- Pontuação: `5000 × e^(−10 × distância / tamanho da zona)`.

## Chave API (não está no repositório)
A chave Google Maps é introduzida no ecrã inicial e fica só no `localStorage` do navegador. Nunca fazer commit da chave.

Configuração recomendada na Google Cloud Console:
1. Ativar **Maps JavaScript API**.
2. Restrição por site: `https://jmfreitas.github.io/*` (e `http://localhost:8000/*` para testes).
3. Restrição de API: apenas Maps JavaScript API.
4. Quotas diárias abaixo do escalão grátis (ex.: Dynamic Street View 150/dia) + alerta de orçamento a $1.

## Testar localmente
```
python -m http.server 8000
```
Abrir http://localhost:8000/

Fronteiras: [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth).
