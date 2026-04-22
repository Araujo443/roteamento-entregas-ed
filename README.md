# roteamento-entregas-ed
Sistema de gerenciamento de entregas urbanas para Cuiabá e Várzea Grande (MT), desenvolvido como atividade avaliativa da disciplina de **Estrutura de Dados**.

---

## 📋 Descrição do Problema

Uma empresa de entregas que atua em Cuiabá e Várzea Grande recebe pedidos continuamente por uma plataforma digital. Cada pedido contém endereço, coordenadas geográficas, horário de solicitação e nível de prioridade (normal ou alta). A empresa possui **3 entregadores fixos** e precisa de um sistema para:

- Organizar pedidos por ordem de chegada (e prioridade)
- Atribuir pedidos a entregadores disponíveis
- Registrar o histórico de entregas realizadas

---

## 🎯 Objetivo do Sistema

- Aplicar as estruturas **Fila (FIFO)** e **Pilha (LIFO)** em um contexto real
- Simular um sistema funcional de distribuição de entregas
- Permitir visualização em tempo real da fila, entregadores e histórico

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
|--------|-----------|
| Backend (estruturas de dados) | Python 3.11+ |
| API REST (opcional) | Flask + Flask-CORS |
| Interface Web | HTML5 + CSS3 + JavaScript (vanilla) |
| Mapa interativo | Leaflet.js + OpenStreetMap/CartoDB |

---

## ▶️ Instruções de Execução

### Interface Web (modo standalone — sem backend)

Basta abrir o arquivo `index.html` diretamente no navegador:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Não é necessário instalar nada. O sistema roda inteiramente no navegador.

---

### Backend Python (opcional)

```bash
# 1. Instale as dependências
pip install flask flask-cors

# 2. Execute o servidor
python app.py

# 3. Acesse a API em http://localhost:5000
```

#### Endpoints da API

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET`  | `/estado` | Estado completo do sistema |
| `POST` | `/pedidos` | Inserir novo pedido |
| `POST` | `/atribuir` | Atribuir próximo pedido a entregador disponível |
| `POST` | `/finalizar/<id>` | Finalizar entrega de um entregador |
| `GET`  | `/historico` | Consultar histórico de entregas (pilha) |

---

## 🧱 Estruturas de Dados Utilizadas

### Fila (FIFO) — `Fila`

```
[Alta #1] → [Alta #2] → [Normal #3] → [Normal #4]
   ↑ frente                              ↑ fim
```

- Utilizada para armazenar os **pedidos pendentes**
- Pedidos chegam pelo fim (`enfileirar`) e saem pela frente (`desenfileirar`)
- Pedidos de **alta prioridade** são inseridos após o último pedido de alta, antes dos pedidos normais — garantindo fairness entre pedidos urgentes

**Operações:**
- `enfileirar(pedido)` — O(n) para alta prioridade, O(1) para normal
- `desenfileirar()` — O(1)
- `listar()` — O(n)

---

### Pilha (LIFO) — `Pilha`

```
   topo → [Entrega mais recente]
           [Entrega anterior    ]
           [Entrega mais antiga ]
```

- Utilizada para o **histórico de entregas realizadas**
- Ao finalizar uma entrega, ela é **empilhada** (`empilhar`)
- A consulta sempre mostra a entrega mais recente primeiro (topo da pilha)

**Operações:**
- `empilhar(entrega)` — O(1)
- `desempilhar()` — O(1)
- `topo()` — O(1)
- `listar()` — O(n), retorna invertido (mais recente primeiro)

---

## 💡 Exemplos de Uso

### Via Interface Web

1. **Inserir pedido normal**: preencha o endereço, coordenadas, selecione "Normal" e clique em "Adicionar Pedido"
2. **Inserir pedido urgente**: mesmo processo com prioridade "🔴 Alta" — o pedido vai para a frente na fila
3. **Atribuir entrega**: clique em "⚡ Atribuir próximo" — o primeiro entregador disponível recebe o pedido do topo da fila
4. **Finalizar entrega**: clique em "✓ Concluir" no cartão do entregador — a entrega é registrada na pilha de histórico

### Via API (cURL)

```bash
# Inserir pedido
curl -X POST http://localhost:5000/pedidos \
  -H "Content-Type: application/json" \
  -d '{"endereco":"Av. do CPA, 1200","latitude":-15.5553,"longitude":-56.0677,"prioridade":"alta"}'

# Atribuir pedido
curl -X POST http://localhost:5000/atribuir

# Finalizar entrega do entregador 1
curl -X POST http://localhost:5000/finalizar/1

# Ver histórico
curl http://localhost:5000/historico
```

---

## 📁 Estrutura do Projeto

```
roteamento-entregas-ed/
├── sistema.py      # Fila, Pilha, Pedido, Entrega, Entregador e SistemaEntregas
├── app.py          # API Flask (opcional)
├── index.html      # Interface web standalone
└── README.md
```

---

## 📌 Decisões de Implementação

- **Pilha e Fila implementadas do zero** (sem uso de `collections.deque` ou bibliotecas externas) para fins didáticos
- **Prioridade na Fila**: pedidos de alta prioridade são inseridos logo após o último pedido de alta, garantindo que múltiplos pedidos urgentes sejam atendidos em ordem de chegada entre si
- **Interface standalone**: o `index.html` reimplementa a lógica das estruturas em JavaScript para funcionar sem necessidade de servidor, facilitando demonstração e entrega
- **Mapa real**: integrado via Leaflet.js com tiles do CartoDB (dark theme), marcando os pedidos pendentes e as localizações ativas dos entregadores

---
