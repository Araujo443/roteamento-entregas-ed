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

[index.html](https://github.com/user-attachments/files/26953821/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>EntregaMT — Roteamento de Entregas</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg:        #0b0f1a;
    --surface:   #111827;
    --surface2:  #1c2537;
    --border:    #263145;
    --accent:    #f97316;
    --accent2:   #fb923c;
    --green:     #22c55e;
    --red:       #ef4444;
    --yellow:    #eab308;
    --text:      #e2e8f0;
    --muted:     #64748b;
    --radius:    10px;
    --mono:      'Space Mono', monospace;
    --sans:      'Syne', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── grid noise ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image:
      linear-gradient(rgba(249,115,22,.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(249,115,22,.04) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  /* ── header ── */
  header {
    position: sticky; top: 0; z-index: 100;
    background: rgba(11,15,26,.9);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    padding: 14px 28px;
    display: flex; align-items: center; gap: 18px;
  }
  .logo-mark {
    width: 38px; height: 38px;
    background: var(--accent);
    border-radius: 8px;
    display: grid; place-items: center;
    font-size: 18px;
  }
  header h1 { font-size: 1.35rem; font-weight: 800; letter-spacing: -.02em; }
  header span { font-family: var(--mono); font-size: .72rem; color: var(--muted); margin-left: auto; }
  .pulse {
    width: 8px; height: 8px; border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 0 0 rgba(34,197,94,.5);
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%   { box-shadow: 0 0 0 0 rgba(34,197,94,.5); }
    70%  { box-shadow: 0 0 0 8px rgba(34,197,94,0); }
    100% { box-shadow: 0 0 0 0 rgba(34,197,94,0); }
  }

  /* ── layout ── */
  main {
    position: relative; z-index: 1;
    max-width: 1280px; margin: 0 auto;
    padding: 28px 20px;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: auto auto auto;
    gap: 18px;
  }

  /* ── stat bar ── */
  .stats-row {
    grid-column: 1 / -1;
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px;
  }
  .stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 18px 22px;
    display: flex; flex-direction: column; gap: 6px;
    transition: border-color .2s;
  }
  .stat-card:hover { border-color: var(--accent); }
  .stat-card .label { font-size: .7rem; font-family: var(--mono); color: var(--muted); text-transform: uppercase; letter-spacing: .1em; }
  .stat-card .value { font-size: 2.2rem; font-weight: 800; color: var(--accent); line-height: 1; }
  .stat-card .sub   { font-size: .72rem; color: var(--muted); }

  /* ── panels ── */
  .panel {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    display: flex; flex-direction: column;
    overflow: hidden;
  }
  .panel-header {
    padding: 14px 18px;
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; gap: 10px;
  }
  .panel-header h2 { font-size: .9rem; font-weight: 700; letter-spacing: .03em; }
  .badge {
    margin-left: auto;
    font-family: var(--mono);
    font-size: .65rem;
    padding: 2px 8px;
    border-radius: 20px;
    background: var(--surface2);
    color: var(--muted);
    border: 1px solid var(--border);
  }
  .badge.fifo { border-color: #3b82f6; color: #60a5fa; }
  .badge.lifo { border-color: #a855f7; color: #c084fc; }

  .panel-body {
    flex: 1;
    overflow-y: auto;
    max-height: 340px;
    padding: 12px;
    display: flex; flex-direction: column; gap: 8px;
  }
  .panel-body::-webkit-scrollbar { width: 4px; }
  .panel-body::-webkit-scrollbar-track { background: transparent; }
  .panel-body::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }

  /* ── pedido card ── */
  .pedido-card, .entregador-card, .historico-card {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px 14px;
    font-size: .82rem;
    line-height: 1.5;
    position: relative;
    transition: border-color .15s, transform .15s;
    animation: slideIn .3s ease;
  }
  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-8px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .pedido-card:hover, .entregador-card:hover, .historico-card:hover {
    border-color: var(--accent);
    transform: translateX(2px);
  }
  .pedido-card.alta { border-left: 3px solid var(--red); }
  .pedido-card.normal { border-left: 3px solid var(--muted); }

  .card-id { font-family: var(--mono); font-size: .65rem; color: var(--muted); }
  .card-endereco { font-weight: 600; margin: 3px 0; }
  .card-meta { font-size: .7rem; color: var(--muted); display: flex; gap: 10px; flex-wrap: wrap; }

  .tag {
    display: inline-flex; align-items: center; gap: 4px;
    font-family: var(--mono); font-size: .6rem;
    padding: 2px 7px; border-radius: 20px;
    font-weight: 700; text-transform: uppercase;
  }
  .tag.alta    { background: rgba(239,68,68,.15); color: var(--red); border: 1px solid rgba(239,68,68,.3); }
  .tag.normal  { background: rgba(100,116,139,.15); color: var(--muted); border: 1px solid var(--border); }
  .tag.disponivel { background: rgba(34,197,94,.12); color: var(--green); border: 1px solid rgba(34,197,94,.3); }
  .tag.em-entrega { background: rgba(249,115,22,.12); color: var(--accent); border: 1px solid rgba(249,115,22,.3); }

  .entregador-card { display: flex; align-items: center; gap: 14px; }
  .avatar {
    width: 38px; height: 38px; border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), #7c3aed);
    display: grid; place-items: center;
    font-weight: 800; font-size: .9rem;
    flex-shrink: 0;
  }
  .entregador-info { flex: 1; min-width: 0; }
  .entregador-nome { font-weight: 700; font-size: .88rem; }
  .entregador-pedido { font-size: .7rem; color: var(--muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

  .btn-finalizar {
    margin-left: auto;
    background: rgba(34,197,94,.15);
    border: 1px solid rgba(34,197,94,.3);
    color: var(--green);
    border-radius: 6px;
    padding: 5px 10px;
    font-family: var(--mono);
    font-size: .65rem;
    cursor: pointer;
    flex-shrink: 0;
    transition: background .15s;
  }
  .btn-finalizar:hover { background: rgba(34,197,94,.3); }
  .btn-finalizar:disabled { opacity: .3; cursor: default; }

  .historico-card { border-left: 3px solid #a855f7; }
  .historico-header { display: flex; align-items: center; gap: 8px; }
  .historico-times { display: flex; gap: 14px; font-family: var(--mono); font-size: .65rem; color: var(--muted); margin-top: 4px; }

  /* ── formulário ── */
  .form-panel { grid-column: 1 / -1; }
  form {
    padding: 18px;
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr auto;
    gap: 12px;
    align-items: end;
  }
  .field { display: flex; flex-direction: column; gap: 5px; }
  .field label { font-size: .68rem; font-family: var(--mono); color: var(--muted); text-transform: uppercase; letter-spacing: .08em; }
  .field input, .field select {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 9px 12px;
    color: var(--text);
    font-family: var(--sans);
    font-size: .83rem;
    outline: none;
    transition: border-color .15s;
  }
  .field input:focus, .field select:focus { border-color: var(--accent); }
  .field select option { background: var(--surface); }

  .btn-primary {
    background: var(--accent);
    color: #fff;
    border: none;
    border-radius: 6px;
    padding: 9px 22px;
    font-family: var(--sans);
    font-weight: 700;
    font-size: .83rem;
    cursor: pointer;
    white-space: nowrap;
    transition: background .15s, transform .1s;
    align-self: end;
  }
  .btn-primary:hover { background: var(--accent2); transform: translateY(-1px); }
  .btn-primary:active { transform: translateY(0); }

  /* ── atribuir btn ── */
  .panel-footer {
    padding: 12px 16px;
    border-top: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
  }
  .panel-footer small { font-family: var(--mono); font-size: .65rem; color: var(--muted); }
  .btn-atribuir {
    background: rgba(249,115,22,.15);
    border: 1px solid rgba(249,115,22,.4);
    color: var(--accent);
    border-radius: 6px;
    padding: 6px 14px;
    font-family: var(--mono);
    font-size: .68rem;
    cursor: pointer;
    font-weight: 700;
    transition: background .15s;
  }
  .btn-atribuir:hover { background: rgba(249,115,22,.3); }

  /* ── mapa placeholder ── */
  .map-panel { grid-column: 3; grid-row: 2 / 4; }
  #mapa {
    width: 100%; height: 100%; min-height: 520px;
    border-radius: 0 0 var(--radius) var(--radius);
  }

  /* ── toast ── */
  #toast {
    position: fixed; bottom: 28px; right: 28px; z-index: 999;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 14px 20px;
    font-size: .83rem;
    max-width: 320px;
    transform: translateY(80px); opacity: 0;
    transition: all .3s cubic-bezier(.34,1.56,.64,1);
    box-shadow: 0 8px 32px rgba(0,0,0,.4);
  }
  #toast.show { transform: translateY(0); opacity: 1; }
  #toast.success { border-left: 3px solid var(--green); }
  #toast.error   { border-left: 3px solid var(--red); }
  #toast.info    { border-left: 3px solid #3b82f6; }

  .empty { text-align: center; color: var(--muted); font-size: .8rem; padding: 28px 0; font-family: var(--mono); }

  @media (max-width: 900px) {
    main { grid-template-columns: 1fr 1fr; }
    .stats-row { grid-template-columns: repeat(2, 1fr); }
    form { grid-template-columns: 1fr 1fr; }
    .map-panel { grid-column: 1 / -1; grid-row: auto; }
  }
  @media (max-width: 580px) {
    main { grid-template-columns: 1fr; }
    .stats-row { grid-template-columns: 1fr 1fr; }
    form { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<header>
  <div class="logo-mark">📦</div>
  <h1>EntregaMT</h1>
  <div class="pulse"></div>
  <span id="clock">--:--:--</span>
</header>

<main>
  <!-- Stats -->
  <div class="stats-row">
    <div class="stat-card">
      <div class="label">Pendentes (Fila)</div>
      <div class="value" id="stat-pendentes">0</div>
      <div class="sub">pedidos na fila FIFO</div>
    </div>
    <div class="stat-card">
      <div class="label">Em Entrega</div>
      <div class="value" id="stat-em-entrega">0</div>
      <div class="sub">entregadores ocupados</div>
    </div>
    <div class="stat-card">
      <div class="label">Disponíveis</div>
      <div class="value" id="stat-disponiveis">0</div>
      <div class="sub">de 3 entregadores</div>
    </div>
    <div class="stat-card">
      <div class="label">Realizadas (Pilha)</div>
      <div class="value" id="stat-realizadas">0</div>
      <div class="sub">no histórico LIFO</div>
    </div>
  </div>

  <!-- Fila de Pedidos -->
  <div class="panel">
    <div class="panel-header">
      <span>📋</span>
      <h2>Fila de Pedidos</h2>
      <span class="badge fifo">FIFO</span>
    </div>
    <div class="panel-body" id="lista-pedidos">
      <div class="empty">Nenhum pedido pendente</div>
    </div>
    <div class="panel-footer">
      <small>alta prioridade vai para frente</small>
      <button class="btn-atribuir" onclick="atribuirPedido()">⚡ Atribuir próximo</button>
    </div>
  </div>

  <!-- Entregadores -->
  <div class="panel">
    <div class="panel-header">
      <span>🛵</span>
      <h2>Entregadores</h2>
      <span class="badge">3 fixos</span>
    </div>
    <div class="panel-body" id="lista-entregadores"></div>
  </div>

  <!-- Mapa -->
  <div class="panel map-panel">
    <div class="panel-header">
      <span>🗺️</span>
      <h2>Mapa — Cuiabá &amp; Várzea Grande</h2>
      <span class="badge">MT</span>
    </div>
    <div id="mapa"></div>
  </div>

  <!-- Histórico -->
  <div class="panel">
    <div class="panel-header">
      <span>🕓</span>
      <h2>Histórico de Entregas</h2>
      <span class="badge lifo">LIFO</span>
    </div>
    <div class="panel-body" id="lista-historico">
      <div class="empty">Nenhuma entrega realizada</div>
    </div>
  </div>

  <!-- Novo Pedido -->
  <div class="panel form-panel">
    <div class="panel-header">
      <span>➕</span>
      <h2>Inserir Novo Pedido</h2>
    </div>
    <form id="form-pedido" onsubmit="inserirPedido(event)">
      <div class="field" style="grid-column: 1 / 3">
        <label>Endereço</label>
        <input id="endereco" type="text" placeholder="Ex: Av. do CPA, 1200 – Cuiabá" required/>
      </div>
      <div class="field">
        <label>Latitude</label>
        <input id="latitude" type="number" step="any" placeholder="-15.601" value="-15.601"/>
      </div>
      <div class="field">
        <label>Longitude</label>
        <input id="longitude" type="number" step="any" placeholder="-56.097" value="-56.097"/>
      </div>
      <div class="field">
        <label>Prioridade</label>
        <select id="prioridade">
          <option value="normal">Normal</option>
          <option value="alta">🔴 Alta</option>
        </select>
      </div>
      <button type="submit" class="btn-primary">Adicionar Pedido</button>
    </form>
  </div>
</main>

<div id="toast"></div>

<!-- Leaflet para mapa real -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>

<script>
// ─── Estado local (simula o backend) ─────────────────────────────────────────

class Fila {
  constructor() { this._dados = []; }
  enfileirar(pedido) {
    if (pedido.prioridade === 'alta') {
      let pos = 0;
      for (let i = 0; i < this._dados.length; i++) {
        if (this._dados[i].prioridade === 'alta') pos = i + 1;
      }
      this._dados.splice(pos, 0, pedido);
    } else {
      this._dados.push(pedido);
    }
  }
  desenfileirar() { return this._dados.length ? this._dados.shift() : null; }
  estaVazia() { return this._dados.length === 0; }
  listar() { return [...this._dados]; }
  tamanho() { return this._dados.length; }
}

class Pilha {
  constructor() { this._dados = []; }
  empilhar(e) { this._dados.push(e); }
  desempilhar() { return this._dados.length ? this._dados.pop() : null; }
  topo() { return this._dados.length ? this._dados[this._dados.length-1] : null; }
  estaVazia() { return this._dados.length === 0; }
  listar() { return [...this._dados].reverse(); }
  tamanho() { return this._dados.length; }
}

const filaPedidos = new Fila();
const pilhaHistorico = new Pilha();

const entregadores = [
  { id:1, nome:'Carlos Silva',  status:'disponivel', entregaAtual: null },
  { id:2, nome:'Ana Oliveira',  status:'disponivel', entregaAtual: null },
  { id:3, nome:'Bruno Costa',   status:'disponivel', entregaAtual: null },
];

function uid() { return Math.random().toString(36).slice(2,8).toUpperCase(); }
function agora() { return new Date().toLocaleTimeString('pt-BR'); }

// Seed inicial
const endsSeed = [
  { end: 'Av. do CPA, 1200 – Cuiabá',                    lat: -15.5553, lng: -56.0677, pri: 'normal' },
  { end: 'R. do Porto, 340 – Várzea Grande',              lat: -15.6476, lng: -56.1320, pri: 'alta'   },
  { end: 'Av. Ten. Cel. Duarte, 850 – Cuiabá',           lat: -15.5960, lng: -56.0969, pri: 'normal' },
  { end: 'Rua Filinto Müller, 223 – Cuiabá',             lat: -15.5978, lng: -56.1008, pri: 'alta'   },
];
endsSeed.forEach(s => filaPedidos.enfileirar({ id: uid(), endereco: s.end, latitude: s.lat, longitude: s.lng, prioridade: s.pri, horario: agora() }));

// ─── Mapa ─────────────────────────────────────────────────────────────────────

const map = L.map('mapa').setView([-15.601, -56.097], 12);
L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
  attribution: '&copy; OpenStreetMap &copy; CARTO', maxZoom: 19
}).addTo(map);

const marcadores = {};

function pinColor(p) { return p === 'alta' ? '#ef4444' : '#f97316'; }

function atualizarMarcadores() {
  // Limpa marcadores antigos de pedidos
  Object.values(marcadores).forEach(m => map.removeLayer(m));
  for (const k in marcadores) delete marcadores[k];

  filaPedidos.listar().forEach(p => {
    const icon = L.divIcon({
      html: `<div style="width:14px;height:14px;border-radius:50%;background:${pinColor(p.prioridade)};border:2px solid #fff;box-shadow:0 0 8px ${pinColor(p.prioridade)}"></div>`,
      iconSize: [14,14], iconAnchor: [7,7], className:''
    });
    marcadores[p.id] = L.marker([p.latitude, p.longitude], {icon})
      .addTo(map)
      .bindPopup(`<b>${p.id}</b><br>${p.endereco}<br>Prioridade: ${p.prioridade}`);
  });

  entregadores.filter(e => e.status === 'em-entrega' && e.entregaAtual).forEach(e => {
    const p = e.entregaAtual.pedido;
    const icon = L.divIcon({
      html: `<div style="width:18px;height:18px;border-radius:50%;background:#22c55e;border:2px solid #fff;display:grid;place-items:center;font-size:9px;">🛵</div>`,
      iconSize: [18,18], iconAnchor: [9,9], className:''
    });
    marcadores['ent_'+e.id] = L.marker([p.latitude, p.longitude], {icon})
      .addTo(map)
      .bindPopup(`<b>${e.nome}</b><br>${p.endereco}`);
  });
}

// ─── Render ───────────────────────────────────────────────────────────────────

function renderTudo() {
  renderPedidos();
  renderEntregadores();
  renderHistorico();
  renderStats();
  atualizarMarcadores();
}

function renderPedidos() {
  const el = document.getElementById('lista-pedidos');
  const pedidos = filaPedidos.listar();
  if (!pedidos.length) { el.innerHTML = '<div class="empty">Fila vazia — nenhum pedido pendente</div>'; return; }
  el.innerHTML = pedidos.map((p, i) => `
    <div class="pedido-card ${p.prioridade}">
      <div style="display:flex;align-items:center;gap:8px">
        <span class="card-id">#${p.id}</span>
        <span class="tag ${p.prioridade}">${p.prioridade === 'alta' ? '🔴 Alta' : 'Normal'}</span>
        ${i === 0 ? '<span class="tag disponivel" style="margin-left:auto">próximo</span>' : ''}
      </div>
      <div class="card-endereco">${p.endereco}</div>
      <div class="card-meta">
        <span>🕐 ${p.horario}</span>
        <span>📍 ${p.latitude.toFixed(4)}, ${p.longitude.toFixed(4)}</span>
      </div>
    </div>
  `).join('');
}

function renderEntregadores() {
  const el = document.getElementById('lista-entregadores');
  el.innerHTML = entregadores.map(e => {
    const ini = e.nome.charAt(0);
    const emEntrega = e.status === 'em-entrega';
    return `
      <div class="entregador-card">
        <div class="avatar">${ini}</div>
        <div class="entregador-info">
          <div class="entregador-nome">${e.nome}</div>
          <div class="entregador-pedido">${emEntrega ? '📦 ' + e.entregaAtual.pedido.endereco : '— aguardando pedido'}</div>
        </div>
        <span class="tag ${emEntrega ? 'em-entrega' : 'disponivel'}">${emEntrega ? 'Em entrega' : 'Disponível'}</span>
        <button class="btn-finalizar" onclick="finalizarEntrega(${e.id})" ${emEntrega ? '' : 'disabled'}>✓ Concluir</button>
      </div>`;
  }).join('');
}

function renderHistorico() {
  const el = document.getElementById('lista-historico');
  const hist = pilhaHistorico.listar();
  if (!hist.length) { el.innerHTML = '<div class="empty">Nenhuma entrega no histórico</div>'; return; }
  el.innerHTML = hist.map((h, i) => `
    <div class="historico-card">
      <div class="historico-header">
        <span class="card-id">#${h.pedido.id}</span>
        ${i === 0 ? '<span class="tag disponivel" style="font-size:.58rem">topo da pilha</span>' : ''}
        <span style="margin-left:auto;font-size:.7rem;color:var(--muted)">🛵 ${h.entregadorNome}</span>
      </div>
      <div class="card-endereco">${h.pedido.endereco}</div>
      <div class="historico-times">
        <span>início: ${h.horarioInicio}</span>
        <span>fim: ${h.horarioConclusao}</span>
      </div>
    </div>
  `).join('');
}

function renderStats() {
  const emEntrega = entregadores.filter(e => e.status === 'em-entrega').length;
  document.getElementById('stat-pendentes').textContent   = filaPedidos.tamanho();
  document.getElementById('stat-em-entrega').textContent  = emEntrega;
  document.getElementById('stat-disponiveis').textContent = 3 - emEntrega;
  document.getElementById('stat-realizadas').textContent  = pilhaHistorico.tamanho();
}

// ─── Ações ────────────────────────────────────────────────────────────────────

function inserirPedido(e) {
  e.preventDefault();
  const endereco  = document.getElementById('endereco').value.trim();
  const latitude  = parseFloat(document.getElementById('latitude').value);
  const longitude = parseFloat(document.getElementById('longitude').value);
  const prioridade = document.getElementById('prioridade').value;

  const pedido = { id: uid(), endereco, latitude, longitude, prioridade, horario: agora() };
  filaPedidos.enfileirar(pedido);

  document.getElementById('endereco').value = '';
  toast(`Pedido #${pedido.id} inserido na fila (${prioridade})`, prioridade === 'alta' ? 'error' : 'success');
  renderTudo();
}

function atribuirPedido() {
  const disponiveis = entregadores.filter(e => e.status === 'disponivel');
  if (!disponiveis.length) { toast('Nenhum entregador disponível no momento', 'error'); return; }
  if (filaPedidos.estaVazia()) { toast('A fila de pedidos está vazia', 'error'); return; }

  const entregador = disponiveis[0];
  const pedido = filaPedidos.desenfileirar();
  const entrega = { pedido, entregadorId: entregador.id, entregadorNome: entregador.nome, horarioInicio: agora(), horarioConclusao: null };
  entregador.status = 'em-entrega';
  entregador.entregaAtual = entrega;

  toast(`Pedido #${pedido.id} atribuído a ${entregador.nome}`, 'info');
  renderTudo();
}

function finalizarEntrega(entregadorId) {
  const entregador = entregadores.find(e => e.id === entregadorId);
  if (!entregador || entregador.status !== 'em-entrega') return;

  const entrega = entregador.entregaAtual;
  entrega.horarioConclusao = agora();
  pilhaHistorico.empilhar(entrega);          // ← empilha no histórico (LIFO)
  entregador.status = 'disponivel';
  entregador.entregaAtual = null;

  toast(`Entrega #${entrega.pedido.id} concluída por ${entrega.entregadorNome} ✓`, 'success');
  renderTudo();
}

// ─── Relógio ──────────────────────────────────────────────────────────────────

function updateClock() {
  document.getElementById('clock').textContent = new Date().toLocaleTimeString('pt-BR');
}
setInterval(updateClock, 1000);
updateClock();

// ─── Toast ────────────────────────────────────────────────────────────────────

let toastTimer;
function toast(msg, type = 'info') {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.className = `show ${type}`;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { el.className = ''; }, 3200);
}

// ─── Init ─────────────────────────────────────────────────────────────────────

renderTudo();
</script>
</body>
</html>

