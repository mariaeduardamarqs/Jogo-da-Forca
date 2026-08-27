🎯 Jogo da Forca — Terminal Edition
Um clássico jogo da forca desenvolvido em JavaScript, executado diretamente no terminal com Node.js. O projeto utiliza o módulo nativo `readline/promises` para capturar as entradas do usuário de forma assíncrona, sem dependências externas.
---
📋 Sobre o projeto
Este é um jogo da forca simples e funcional, ideal para praticar lógica de programação, manipulação de strings e arrays, além do uso de operações assíncronas em Node.js. O jogador deve adivinhar uma palavra secreta, letra por letra, antes que suas tentativas (vidas) se esgotem.
---
✨ Funcionalidades
🎲 Sorteio aleatório de palavras a partir de uma lista pré-definida
⌨️ Entrada de letras via terminal, com conversão automática para maiúsculas
❤️ Sistema de vidas (6 tentativas)
🔍 Exibição do progresso da palavra a cada rodada
🏆 Mensagens de vitória e derrota ao final da partida
---
🛠️ Tecnologias utilizadas
Node.js
Módulo nativo `readline/promises`
---
📦 Pré-requisitos
Antes de começar, certifique-se de ter o Node.js instalado em sua máquina. Você pode verificar a versão instalada com:
```bash
node -v
```
---
🚀 Como executar
Clone este repositório:
```bash
git clone https://github.com/mariaeduardamarqs/jogo-da-forca.git
```
Acesse a pasta do projeto:
```bash
cd jogo-da-forca
```
Execute o jogo:
```bash
node index.js
```
> Substitua `index.js` pelo nome do arquivo principal do seu projeto, caso seja diferente.
---
🎮 Como jogar
Ao iniciar, o jogo sorteia uma palavra secreta e exibe espaços correspondentes ao número de letras.
Digite uma letra e pressione Enter.
Se a letra estiver na palavra, ela será revelada em sua respectiva posição.
Se a letra não estiver na palavra, você perde uma vida.
O jogo termina quando:
Você descobre todas as letras da palavra (vitória); ou
Suas vidas chegam a zero (derrota).
---
📁 Estrutura do código
O jogo é organizado em uma única função assíncrona `iniciarJogo()`, responsável por:
Etapa	Descrição
Sorteio	Seleciona uma palavra aleatória do array `palavras`
Loop principal	Controla o fluxo do jogo enquanto houver tentativas disponíveis
Validação	Verifica se a letra digitada existe na palavra secreta
Controle de vidas	Decrementa as vidas em caso de erro
Condição de fim	Encerra o jogo em caso de vitória ou derrota
---
🔮 Possíveis melhorias futuras
[ ] Adicionar dificuldade progressiva (categorias de palavras)
[ ] Exibir um desenho ASCII da forca conforme os erros
[ ] Impedir a repetição de letras já digitadas
[ ] Adicionar sistema de pontuação
[ ] Permitir múltiplas rodadas sem reiniciar o programa
---
🤝 Contribuindo
Contribuições são sempre bem-vindas! Sinta-se à vontade para abrir uma issue ou enviar um pull request com sugestões e melhorias.
---
📄 Licença
Este projeto está sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.
---
Desenvolvido pela Maria Eduarda Chub Marques