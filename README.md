# Cardápio Patty Lanches

Página estática de uma única tela que exibe o cardápio do Patty Lanches como imagem.

## O que tem na página

- Um único `index.html`, sem CSS ou JavaScript separados.
- A imagem `cardapio.jpg` centralizada (686 × 980 px), com lanches, filézinho de frango, filézinho mignon, omeletão, adicionais, preços, horário de atendimento e contato de delivery.
- Fundo com uma imagem carregada de um site externo (URL definida no atributo `style` do `<body>`).

## Estrutura

```
index.html    # página
cardapio.jpg  # imagem do cardápio
```

## Tecnologias

- HTML puro (estilos inline)

## Como abrir localmente

Abra o `index.html` direto no navegador, ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
npx serve .
# ou
python -m http.server 8000
```

Depois acesse o endereço mostrado no terminal (no caso do Python, `http://localhost:8000`).

## Como atualizar o cardápio

Substitua o arquivo `cardapio.jpg` por uma nova imagem com o mesmo nome. Se as proporções mudarem, ajuste os atributos `width` e `height` da tag `<img>` no `index.html`.

## Observações

- O fundo depende de uma imagem hospedada em outro domínio; se ela sair do ar, a página fica sem fundo, mas o cardápio continua aparecendo.
- O arquivo não declara `<!DOCTYPE html>`, `charset` nem `viewport`, então em celulares a imagem é exibida em tamanho fixo.
