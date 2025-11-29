## Ao Clicar em comprar um produto na tela inicial, ou no ícone de carrinho da appbar, o usuário será redirecionado para essa tela. Onde será exibido os itens do carrinho (com opção de removê-los), o subtotal da compra, textfield para cupom de desconto, o preço com desconto, e os botões de finalizar compra e limpar carrinho
<img width="1918" height="1079" alt="image" src="https://github.com/user-attachments/assets/cf5dc878-582c-4c95-8a57-3ad271f3e9d3" />

***

## CÓDIGO

***
## Produtos à esquerda
<img width="1494" height="826" alt="image" src="https://github.com/user-attachments/assets/99ebd6a6-3167-44f9-b268-5169d6f3697f" />

***
## Resumo da compra à direita
<img width="1498" height="865" alt="image" src="https://github.com/user-attachments/assets/7d66dbfa-214a-4504-b17b-d566e3cebec5" />

***

## Carrinho controller e repositorios

***
## Esse controller controla tudo o que acontece no carrinho de compras do usuário utilizando Session para armazenar os itens.
### Ele usa dois repositórios:
### CarrinhoRep -> cuida do carrinho (adicionar, remover, calcular total, etc.)
### ProdutoRep -> busca informações dos produtos no banco
<img width="1139" height="524" alt="image" src="https://github.com/user-attachments/assets/c9212f3f-dbd6-4419-8660-8faf1c319204" />

***

##  Na public async index() -> Busca todos os itens guardados na Session -> Para cada item, carrega os dados do produto no banco -> Calcula o total do  carrinho -> Envia tudo para o usuario ver.

***
<img width="1503" height="861" alt="image" src="https://github.com/user-attachments/assets/e19d0fca-3636-4688-a4ca-08344afe7a5c" />

***

## esse é o código dos botões finalizar compra, limpar carrinho, remover produtos, continuar comprando e etc.