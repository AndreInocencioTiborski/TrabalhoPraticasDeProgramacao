# 🎟️ Sistema de Venda de Ingressos

Trabalho da disciplina de **Práticas de Programação** — 1º período de Análise e Desenvolvimento de Sistemas na Gran Faculdade.

Simulador de venda de ingressos feito em **JavaScript**, que processa uma fila de pedidos, controla o estoque de cada tipo de ingresso e calcula o valor total da compra.

---

## 📋 Sobre o projeto

O programa recebe uma fila de pedidos (`inteira`, `meia` ou `vip`) e, para cada um:

- verifica se ainda há ingressos disponíveis;
- desconta do estoque e registra a venda;
- exibe o tipo, o valor e quantos ingressos restam;
- ao final, mostra o resumo com o valor total e a quantidade de cada tipo.

Quando os ingressos de uma categoria acabam, o programa avisa que estão esgotados.

## 💰 Tipos de ingresso

| Tipo    | Valor     | Estoque inicial |
|---------|-----------|-----------------|
| Inteira | R$ 30,00  | 200 (compartilhado com a Meia) |
| Meia    | R$ 15,00  | 200 (compartilhado com a Inteira) |
| VIP     | R$ 60,00  | 50              |

## 🧠 Conceitos praticados

- Variáveis e constantes (`let` e `const`)
- Arrays (fila de pedidos)
- Laço de repetição `for...of`
- Estruturas condicionais: `switch/case` e `if/else`
- Operadores de incremento e decremento (`++` e `--`)
- Template strings e formatação de valores com `toFixed(2)`
- Saída no console com `console.log`

## 🚀 Como executar

**Pré-requisito:** ter o [Node.js](https://nodejs.org/) instalado.

```bash
# Clone o repositório
git clone https://github.com/AndreInocencioTiborski/TrabalhoPraticasDeProgramacao.git

# Entre na pasta
cd TrabalhoPraticasDeProgramacao

# Execute o programa
node main.js
```

Para testar outros cenários, edite a lista de pedidos no início do `main.js`:

```javascript
let pedidos = ["vip", "inteira", "meia"];
```

## 🖥️ Exemplo de saída

```
1 Ingresso VIP
Valor: R$ 60.00
Ingressos VIP restantes: 49
1 Ingresso Inteira
Valor: R$ 30.00
Ingressos restantes: 199
1 Ingresso Meia
Valor: R$ 15.00
Ingressos restantes: 198

 ==================
Valor total: R$ 105.00
Você pediu ao todo:
1 Ingresso(s) Inteira(s)
1 Ingresso(s) Meia(s)
1 Ingresso(s) Vip(s)
Fim da compra
```

## 👨‍💻 Autor

**André Inocencio Tiborski**
[GitHub](https://github.com/AndreInocencioTiborski) • [LinkedIn](https://www.linkedin.com/in/andreinocenciotiborski/)

---
📚 Projeto acadêmico desenvolvido para fins de estudo.
