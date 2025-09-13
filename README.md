# QuantumFinance — Sistema de Recomendação (POC)

Prova de conceito desenvolvida para a disciplina **Sistemas de Recomendação** do MBA FIAP, aplicada ao contexto de **Open Finance**.

---

## 📌 Objetivo
Construir um sistema de recomendação híbrido capaz de sugerir **produtos financeiros relevantes** para clientes da QuantumFinance, combinando diferentes critérios:

- **CR1 — Similaridade (CF User-Based)**: recomenda com base em usuários semelhantes.  
- **CR2 — Popularidade**: prioriza serviços mais utilizados na base.  
- **CR3 — Prioridade de negócio**: incorpora metas estratégicas da Fintech.  
- **CR4 — Aleatoriedade**: insere exploração controlada para diversificação.

Os critérios são ponderados e combinados em um **score final**, gerando um ranking de recomendações por cliente.

---

## 📂 Estrutura do Projeto
```
.
├── data/
│   └── clientes_max4.txt   # Dataset sintético (~170 clientes × 8 serviços)
├── notebooks/
│   └── recsys_quantumfinance.ipynb   # Notebook principal com a POC
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Instalação

Crie um ambiente virtual e instale as dependências:

```bash
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows

pip install -r requirements.txt
```

---

## ▶️ Uso

Abra o notebook:

```bash
jupyter notebook notebooks/recsys_quantumfinance.ipynb
```

Etapas principais:
1. **Carregamento do dataset** (usuário × serviço, valores 0–10).  
2. **Cálculo de similaridade entre usuários** (distância euclidiana normalizada).  
3. **Aplicação dos critérios CR1–CR4**.  
4. **Combinação ponderada em um score final**.  
5. **Geração do Top-3 de recomendações por cliente**.  
6. **Visualizações**:
   - Barras agrupadas (quantidade por posição 1/2/3).  
   - Barras empilhadas (% no Top-3).  
   - Heatmap (serviço × posição).

---

## 📊 Exemplo de Visualização

Exemplo de gráfico mostrando quantas vezes cada serviço foi recomendado em 1º, 2º e 3º lugar:

*(adicione aqui um print gerado pelo notebook)*

---

## 🔍 Conclusão

O sistema demonstra como diferentes **pesos e prioridades de negócio** afetam diretamente os produtos recomendados, oferecendo flexibilidade para alinhar as recomendações tanto ao **perfil do cliente** quanto à **estratégia da Fintech**.  

Essa POC valida a viabilidade do uso de **Sistemas de Recomendação no Open Finance**, servindo como base para evoluções futuras em produção.

---

## 👤 Autor
Jefferson de Souza Santos — MBA Data Science & AI — FIAP
