# Go WebSocket Example

Este projeto demonstra um programa simples de WebSocket em Go.

## Descrição

O objetivo é mostrar como criar um servidor WebSocket básico em Go, permitindo comunicação bidirecional entre o servidor e clientes web. O projeto inclui um arquivo `websocket.go` com a implementação do servidor e um arquivo `index.html` para testar a conexão via navegador.

## Estrutura do Projeto

- `websocket.go`: Código-fonte do servidor WebSocket em Go.
- `index.html`: Página web para conectar e interagir com o servidor WebSocket.
- `go.mod` e `go.sum`: Gerenciamento de dependências do Go.

## Como Executar

1. **Instale o Go** (https://golang.org/dl/)
2. No terminal, execute o servidor:
   ```powershell
   go run websocket.go
   ```
3. Abra o arquivo `index.html` em um navegador para testar a comunicação WebSocket.

## Funcionamento

- O servidor aceita conexões WebSocket e permite o envio/recebimento de mensagens.
- O cliente web (`index.html`) conecta ao servidor e pode enviar mensagens, recebendo respostas em tempo real.

## Referências
- [Documentação oficial do Go WebSocket](https://pkg.go.dev/golang.org/x/net/websocket)
- [WebSocket MDN](https://developer.mozilla.org/pt-BR/docs/Web/API/WebSockets_API)

---

Sinta-se à vontade para modificar e expandir este exemplo conforme necessário.
