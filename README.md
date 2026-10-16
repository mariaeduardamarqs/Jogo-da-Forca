## 📑 Sumário

- [Sobre](#-sobre)
- [Como jogar](#-como-jogar)
- [Como executar](#-como-executar)
- [Como funciona](#-como-funciona)
- [Exemplo de partida](#-exemplo-de-partida)

---

## 📖 Sobre

Um jogo da forca simples, jogado pelo terminal. O programa sorteia uma palavra relacionada a programação e o jogador tenta descobri-la chutando uma letra por vez.

## 🎮 Como jogar

1. O jogo sorteia uma palavra e mostra um traço (`_`) para cada letra.
2. A cada rodada, digite **uma letra**.
3. Se a letra existir na palavra, ela aparece nas posições corretas.
4. Se não existir, você perde **1 vida** (começa com **6**).
5. **Vitória:** descobrir todas as letras. **Derrota:** ficar sem vidas.

**Palavras possíveis:** `BACKEND` · `NODEJS` · `JAVASCRIPT` · `EXPRESS` · `SERVIDOR` · `TERMINAL`

## 🚀 Como executar

**Requisito:** Node.js 17 ou superior (usa `readline/promises`).

```bash
node nome-do-arquivo.js
```

## ⚙️ Como funciona

| Etapa | O que acontece |
|---|---|
| **Sorteio** | `Math.random()` escolhe um índice da lista de palavras. |
| **Estado do jogo** | Um array de `_` representa as letras ainda não descobertas. |
| **Leitura** | `readline/promises` captura a letra e `toUpperCase()` ignora maiúsculas e minúsculas. |
| **Verificação** | Um `for` percorre a palavra e revela todas as posições da letra acertada. |
| **Vidas** | Se nenhuma posição bater, o jogador perde uma vida. |
| **Fim de jogo** | O laço `while` termina na vitória ou quando as vidas chegam a 0. |

**Conceitos usados:** `async/await`, laços (`while` e `for`), arrays, funções e entrada de dados no terminal.

## 🖥️ Exemplo de partida

```text
=== Bem-vindo ao Jogo da Forca ===

Vidas restantes: <3 6

Palavra atual: _ _ _ _ _ _
Digite uma letra: E

Palavra atual: _ _ _ _ _ _
Digite uma letra: S
...
[VITORIA] Parabéns! Você descobriu a palavra: SERVIDOR
```
