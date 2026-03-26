# Explanações (requisito do enunciado)

## Como a reatividade do Vue atua na atualização do resultado

Os dados declarados em `data()` são reativos. Quando o método `calcular()` altera `this.resultado`, o Vue detecta a mudança e atualiza automaticamente o trecho do template que usa `{{ resultado }}`, exibindo o novo valor na tela sem manipular o DOM manualmente.

## Qual a função das diretivas utilizadas na interface

- **v-model**: liga os dois inputs aos dados `num1` e `num2` (two-way binding): o valor do campo e a variável ficam sincronizados.
- **@click**: associa o clique do botão ao método `calcular`, passando a operação ('somar', 'subtrair', 'multiplicar', 'dividir').
- **{{ }}** (interpolação): exibe o valor atual de `resultado` (ou '—' quando null) e é atualizada automaticamente sempre que `resultado` muda.

## Como o método de cálculo se integra à lógica do componente

O método `calcular(operacao)` lê `num1` e `num2` do estado (data), valida se são números, executa a operação escolhida no `switch` e atribui o valor a `this.resultado`. Como `resultado` é reativo, a parte da interface que mostra o resultado é atualizada sozinha. O componente fica organizado: estado em `data()`, regra de negócio em `methods`, e o template usa as diretivas para conectar dados, eventos e exibição.
