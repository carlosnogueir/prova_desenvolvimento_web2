# Respostas — Prova Prática Individual de DW2 — Versão C

Nome: Carlos Daniel Nogueira Silva
RA:

## R1 (Item 10)

Status da página  /  : 302

Status da API  /api/oficinas  : 401

Explicação: A página inicial redireciona para a tela de login (302). A API não redireciona: sem autenticação, responde diretamente com 401 e uma mensagem de erro em JSON.

## R2 (Item 11)

Status observado: 405

Explicação: O servidor reconheceu o endereço `/api/oficinas`, mas não permite o método PUT nessa rota. Por isso, respondeu “Method Not Allowed” (método não permitido).
