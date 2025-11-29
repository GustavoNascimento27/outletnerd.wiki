## O usuário pode se cadastrar e logar em sua conta no nosso e-commerce, para isso, basta clicar no icone de user da appbar para ser redirecionado para a tela onde sera realizado o processo de cadastro e login.
<img width="1918" height="948" alt="image" src="https://github.com/user-attachments/assets/d6001baf-f9d9-4fb1-a50e-452c2eda6ea5" />
<img width="1919" height="952" alt="image" src="https://github.com/user-attachments/assets/be092a2f-afc8-4cdb-90b1-f0224ade54a5" />

***

## No caso do login, caso o usuário já esteja logado, essa tela aparecerá:
<img width="1919" height="769" alt="image" src="https://github.com/user-attachments/assets/9064e7f1-6f00-4a51-9dbc-fa1a4a9d9cf9" />

***
# CÓDIGO 

***







## View Cadastro
<img width="1143" height="516" alt="image" src="https://github.com/user-attachments/assets/21a02e41-82d7-4dc0-8cba-739b9801bf36" />

***

##  Views Login (logado e não logado) 
<img width="1086" height="751" alt="image" src="https://github.com/user-attachments/assets/3539c42a-e701-45c3-9306-e493fb55214c" />

***

## A classe LoginCliente é responsável por gerenciar o login do cliente usando a Session.

## na verificação da chave na Session

## Se não existir, retorna null significando que o cliente não está logado,
## Mas se existir, le a string JSON da Session e retorna o cliente logado.

<img width="1160" height="684" alt="image" src="https://github.com/user-attachments/assets/3f4a5e23-d3dd-4666-8a45-3c28ff71d61b" />

***


<img width="1447" height="813" alt="image" src="https://github.com/user-attachments/assets/4097e7ff-49de-43c8-8a34-a9212c235184" />

## A autenticação acontece na controller, vemos os cases de "cadastro bem-sucedido", "login bem-sucedido" e "login mal-sucedido"
