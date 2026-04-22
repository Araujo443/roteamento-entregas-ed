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
"""
API Flask para o Sistema de Roteamento de Entregas
"""

from flask import Flask, jsonify, request
from flask_cors import CORS
from sistema import SistemaEntregas

app = Flask(__name__)
CORS(app)

sistema = SistemaEntregas()

# ─── Seed de dados iniciais ───────────────────────────────────────────────────

def seed():
    sistema.inserir_pedido("Av. do CPA, 1200 - Cuiabá", -15.5553, -56.0677, "normal")
    sistema.inserir_pedido("R. do Porto, 340 - Várzea Grande", -15.6476, -56.1320, "alta")
    sistema.inserir_pedido("Av. Tenente Coronel Duarte, 850 - Cuiabá", -15.5960, -56.0969, "normal")
    sistema.inserir_pedido("Rua Filinto Müller, 223 - Cuiabá", -15.5978, -56.1008, "alta")

seed()

# ─── Rotas ────────────────────────────────────────────────────────────────────

@app.route("/estado", methods=["GET"])
def estado():
    return jsonify(sistema.estado())


@app.route("/pedidos", methods=["POST"])
def inserir_pedido():
    data = request.json
    pedido = sistema.inserir_pedido(
        endereco=data["endereco"],
        latitude=float(data.get("latitude", -15.601)),
        longitude=float(data.get("longitude", -56.097)),
        prioridade=data.get("prioridade", "normal"),
    )
    return jsonify({"sucesso": True, "pedido": pedido.to_dict()}), 201


@app.route("/atribuir", methods=["POST"])
def atribuir():
    resultado = sistema.atribuir_pedido()
    if resultado is None:
        return jsonify({"sucesso": False, "mensagem": "Nenhum entregador disponível ou fila vazia"}), 400
    entregador, pedido = resultado
    return jsonify({
        "sucesso": True,
        "entregador": entregador.to_dict(),
        "pedido": pedido.to_dict(),
    })


@app.route("/finalizar/<int:entregador_id>", methods=["POST"])
def finalizar(entregador_id):
    entrega = sistema.finalizar_entrega(entregador_id)
    if entrega is None:
        return jsonify({"sucesso": False, "mensagem": "Entregador não encontrado ou não está em entrega"}), 400
    return jsonify({"sucesso": True, "entrega": entrega.to_dict()})


@app.route("/historico", methods=["GET"])
def historico():
    return jsonify([e.to_dict() for e in sistema.consultar_historico()])


if __name__ == "__main__":
    app.run(debug=True, port=5000)


"""
Sistema de Roteamento de Entregas - Cuiabá e Várzea Grande (MT)
Estruturas de Dados: Fila (FIFO) e Pilha (LIFO)
"""

import uuid
from datetime import datetime
from dataclasses import dataclass, field
from typing import Optional
from enum import Enum


# ─── Enums e Tipos ────────────────────────────────────────────────────────────

class Prioridade(Enum):
    NORMAL = "normal"
    ALTA = "alta"


class StatusEntregador(Enum):
    DISPONIVEL = "disponível"
    EM_ENTREGA = "em entrega"


# ─── Estruturas de Dados ──────────────────────────────────────────────────────

class Fila:
    """
    Fila FIFO para gerenciar pedidos pendentes.
    Pedidos de alta prioridade são inseridos à frente dos pedidos normais.
    """

    def __init__(self):
        self._dados = []

    def enfileirar(self, pedido):
        """Insere pedido na fila respeitando prioridade."""
        if pedido.prioridade == Prioridade.ALTA:
            # Encontra a posição após o último pedido de alta prioridade
            pos = 0
            for i, p in enumerate(self._dados):
                if p.prioridade == Prioridade.ALTA:
                    pos = i + 1
            self._dados.insert(pos, pedido)
        else:
            self._dados.append(pedido)

    def desenfileirar(self):
        """Remove e retorna o primeiro pedido da fila."""
        if self.esta_vazia():
            return None
        return self._dados.pop(0)

    def esta_vazia(self):
        return len(self._dados) == 0

    def tamanho(self):
        return len(self._dados)

    def listar(self):
        return list(self._dados)

    def __repr__(self):
        return f"Fila({len(self._dados)} pedidos)"


class Pilha:
    """
    Pilha LIFO para histórico de entregas realizadas.
    A entrega mais recente fica no topo.
    """

    def __init__(self):
        self._dados = []

    def empilhar(self, entrega):
        """Adiciona entrega ao topo da pilha."""
        self._dados.append(entrega)

    def desempilhar(self):
        """Remove e retorna a entrega do topo."""
        if self.esta_vazia():
            return None
        return self._dados.pop()

    def topo(self):
        """Retorna o elemento do topo sem remover."""
        if self.esta_vazia():
            return None
        return self._dados[-1]

    def esta_vazia(self):
        return len(self._dados) == 0

    def tamanho(self):
        return len(self._dados)

    def listar(self):
        """Retorna lista com mais recente primeiro."""
        return list(reversed(self._dados))

    def __repr__(self):
        return f"Pilha({len(self._dados)} entregas)"


# ─── Modelos de Dados ─────────────────────────────────────────────────────────

@dataclass
class Pedido:
    endereco: str
    latitude: float
    longitude: float
    prioridade: Prioridade = Prioridade.NORMAL
    id: str = field(default_factory=lambda: str(uuid.uuid4())[:8].upper())
    horario_solicitacao: str = field(default_factory=lambda: datetime.now().strftime("%H:%M:%S"))

    def to_dict(self):
        return {
            "id": self.id,
            "endereco": self.endereco,
            "latitude": self.latitude,
            "longitude": self.longitude,
            "prioridade": self.prioridade.value,
            "horario_solicitacao": self.horario_solicitacao,
        }


@dataclass
class Entrega:
    pedido: Pedido
    entregador_id: int
    entregador_nome: str
    horario_inicio: str = field(default_factory=lambda: datetime.now().strftime("%H:%M:%S"))
    horario_conclusao: Optional[str] = None

    def finalizar(self):
        self.horario_conclusao = datetime.now().strftime("%H:%M:%S")

    def to_dict(self):
        return {
            "pedido": self.pedido.to_dict(),
            "entregador_id": self.entregador_id,
            "entregador_nome": self.entregador_nome,
            "horario_inicio": self.horario_inicio,
            "horario_conclusao": self.horario_conclusao,
        }


@dataclass
class Entregador:
    id: int
    nome: str
    status: StatusEntregador = StatusEntregador.DISPONIVEL
    entrega_atual: Optional[Entrega] = None

    def atribuir_entrega(self, entrega: Entrega):
        self.status = StatusEntregador.EM_ENTREGA
        self.entrega_atual = entrega

    def liberar(self):
        self.status = StatusEntregador.DISPONIVEL
        self.entrega_atual = None

    def to_dict(self):
        return {
            "id": self.id,
            "nome": self.nome,
            "status": self.status.value,
            "entrega_atual": self.entrega_atual.to_dict() if self.entrega_atual else None,
        }


# ─── Sistema Principal ────────────────────────────────────────────────────────

class SistemaEntregas:
    """
    Sistema principal de gerenciamento de entregas.
    Utiliza Fila para pedidos pendentes e Pilha para histórico.
    """

    def __init__(self):
        self.fila_pedidos = Fila()
        self.historico = Pilha()
        self.entregadores = [
            Entregador(1, "Carlos Silva"),
            Entregador(2, "Ana Oliveira"),
            Entregador(3, "Bruno Costa"),
        ]

    # ── Pedidos ───────────────────────────────────────────────────────────────

    def inserir_pedido(self, endereco: str, latitude: float, longitude: float,
                       prioridade: str = "normal") -> Pedido:
        """Cria e enfileira um novo pedido."""
        p = Prioridade.ALTA if prioridade.lower() == "alta" else Prioridade.NORMAL
        pedido = Pedido(endereco=endereco, latitude=latitude, longitude=longitude, prioridade=p)
        self.fila_pedidos.enfileirar(pedido)
        return pedido

    def listar_pedidos_pendentes(self):
        """Retorna lista de pedidos na fila."""
        return self.fila_pedidos.listar()

    # ── Entregadores ──────────────────────────────────────────────────────────

    def entregadores_disponiveis(self):
        return [e for e in self.entregadores if e.status == StatusEntregador.DISPONIVEL]

    def atribuir_pedido(self) -> Optional[tuple]:
        """
        Atribui o próximo pedido da fila ao primeiro entregador disponível.
        Retorna (entregador, pedido) ou None se não houver disponibilidade.
        """
        disponiveis = self.entregadores_disponiveis()
        if not disponiveis or self.fila_pedidos.esta_vazia():
            return None

        entregador = disponiveis[0]
        pedido = self.fila_pedidos.desenfileirar()
        entrega = Entrega(
            pedido=pedido,
            entregador_id=entregador.id,
            entregador_nome=entregador.nome,
        )
        entregador.atribuir_entrega(entrega)
        return entregador, pedido

    # ── Histórico ─────────────────────────────────────────────────────────────

    def finalizar_entrega(self, entregador_id: int) -> Optional[Entrega]:
        """
        Finaliza entrega do entregador, libera-o e registra no histórico (pilha).
        """
        entregador = next((e for e in self.entregadores if e.id == entregador_id), None)
        if not entregador or entregador.status != StatusEntregador.EM_ENTREGA:
            return None

        entrega = entregador.entrega_atual
        entrega.finalizar()
        self.historico.empilhar(entrega)
        entregador.liberar()
        return entrega

    def consultar_historico(self):
        """Retorna histórico completo (mais recente primeiro)."""
        return self.historico.listar()

    # ── Estado do Sistema ─────────────────────────────────────────────────────

    def estado(self):
        return {
            "pedidos_pendentes": [p.to_dict() for p in self.listar_pedidos_pendentes()],
            "entregadores": [e.to_dict() for e in self.entregadores],
            "historico": [e.to_dict() for e in self.consultar_historico()],
            "stats": {
                "total_pendentes": self.fila_pedidos.tamanho(),
                "total_realizadas": self.historico.tamanho(),
                "entregadores_disponiveis": len(self.entregadores_disponiveis()),
            }
        }


