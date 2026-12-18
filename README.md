# Jogo de Digitação — jQuery

Projeto educacional de digitação, com exercícios de velocidade de escrita, contagem de palavras e placar. Baseado no mini-projeto Alura Typer, conforme a documentação do servidor original.

## Funcionalidades da interface
- Informar nome do jogador e reescrever uma frase.
- Contagem regressiva, palavras e caracteres.
- Reiniciar o jogo, escolher frases e visualizar o placar.
- Controles para sincronização de resultados.

## Tecnologias
HTML, CSS, JavaScript, jQuery, Materialize, Node.js, Express e NeDB.

## Estrutura
- `JogoDigitalização/public/`: interface, scripts e estilos; entrada `principal.html`.
- `JogoDigitalização/servidor/`: backend Node.js e base local.

## Execução de estudo
```bash
cd "JogoDigitalização/servidor"
npm install
npm start
```
O servidor está configurado na porta 3000. A interface encontra-se em `public/principal.html`; confirme o caminho servido pela configuração Express. As dependências são históricas e precisam de revisão antes de exposição à internet. A execução não foi testada nesta revisão.

## English
A jQuery typing exercise with timer, counters and leaderboard, based on the original Alura Typer educational project.
