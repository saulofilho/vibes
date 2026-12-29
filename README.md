# vibes

Manchas de cor com grão, em movimento, feitas em código: um único `index.html` com WebGL2, sem bibliotecas nem imagens.

![Manchas de cor com grão em vermelho, verde e azul sobre fundo escuro, com a barra de paletas](.github/images/screenshot.webp)

Estudo do fundo da capa do livro *Vibes em Análise*, de André Alves e Lucas Liedke. Projeto pessoal, sem ligação com os autores ou a editora.

## Como funciona

- **Calor:** nove manchas gaussianas somadas formam um mapa de calor, e cada nível de calor vira uma cor da paleta.
- **Grão:** o ruído entra no calor, não na cor. Por isso aparece nas passagens entre as cores e some nas áreas lisas.
- **Movimento:** as manchas flutuam, ondulam e pulsam. O primeiro quadro é a composição original, reposicionada para preencher a janela em qualquer proporção.

## Controles

| Controle | O que faz |
|---|---|
| círculos, `←` `→` | troca a paleta (são 10) |
| `F` ou duplo clique | entra e sai da tela cheia |
| `espaço` | pausa ou continua |
| `0` | volta à composição inicial |
| `S` | salva um PNG na proporção da tela (lado maior com 3840 px) |
| `?parado` | abre sem animação |
| `#Oceano` | abre direto numa paleta |

## Rodar

```bash
python3 -m http.server 9423
```
