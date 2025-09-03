# Blockchain em Go

Este projeto é uma implementação simples de **blockchain** escrita em Go, com uma API REST criada usando Gorilla Mux.  
Ele permite visualizar e adicionar blocos à cadeia, simulando o funcionamento básico de um blockchain.

---

## 🚀 Funcionalidades
- Criar e validar blocos.
- Verificar integridade da blockchain.
- API REST para interação:
  - `GET /` → retorna a blockchain atual.
  - `POST /` → adiciona um novo bloco com base no valor de BPM informado.

---

## ⚙️ Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/NathanRDutra/blockchain_go.git
   cd blockchain_go
2. Baixe as dependências:
   
    bash
    go mod tidy

3.Crie um arquivo .env com a porta desejada:

    env
    ADDR=8080
    
4.Execute o servidor:

    bash
    go run main.go
    
5.Teste no navegador ou via cURL:

  Visualizar blockchain

    bash
    curl http://localhost:8080

  Adicionar bloco

    bash
    curl -X POST -H "Content-Type: application/json" -d '{"BPM":70}' http://localhost:8080


🛠 Tecnologias usadas
Go (Golang)
Gorilla Mux
SHA256 para hashing
godotenv para variáveis de ambiente

📌 Observação
Este projeto é apenas educacional e não deve ser usado em produção.
O objetivo é demonstrar o funcionamento interno de um blockchain.

