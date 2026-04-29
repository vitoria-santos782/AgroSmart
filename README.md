# 🌱 AgroSmart — Crop Recommendation Decision Tree

Interface educacional interativa de árvore de decisão para recomendação de culturas agrícolas, baseada no dataset Kaggle "Crop Recommendation Dataset".

---

## 📁 Estrutura do projeto

```
agrosmart/
├── index.html              ← Página principal (HTML semântico)
├── README.md               ← Este arquivo
└── static/
    ├── css/
    │   └── style.css       ← Todos os estilos (variáveis, componentes, responsivo)
    ├── data/
    │   └── crops.js        ← Dataset: 12 culturas, médias reais do Kaggle, presets
    └── js/
        ├── model.js        ← Lógica da árvore de decisão (classify, normalizeForRadar)
        ├── charts.js       ← Renderização dos gráficos (Chart.js: radar + bar)
        └── app.js          ← Controlador principal da UI (sliders, presets, render)
```

---

## 🚀 Como rodar

### Opção 1 — Python 
```bash
cd agrosmart
python -m http.server 8080
# Acesse: http://localhost:8080
```

### Opção 2 — Node.js
```bash
cd agrosmart
npx serve .
# Acesse: http://localhost:3000
```

### Opção 3 — VS Code
Instale a extensão **Live Server** e clique em "Go Live" com o `index.html` aberto.

> ⚠️ Não abra o `index.html` diretamente no navegador (protocolo `file://`), pois os scripts externos não carregarão corretamente.

---

## 📊 Dataset

| Atributo      | Unidade | Mínimo | Máximo | Descrição              |
|---------------|---------|--------|--------|------------------------|
| N             | kg/ha   | 0      | 140    | Nitrogênio no solo     |
| P             | kg/ha   | 5      | 145    | Fósforo no solo        |
| K             | kg/ha   | 5      | 205    | Potássio no solo       |
| temperatura   | °C      | 8      | 44     | Temperatura média      |
| umidade       | %       | 14     | 100    | Umidade relativa do ar |
| chuva_mm      | mm      | 20     | 300    | Precipitação anual     |
| ph            | —       | 3.5    | 9.5    | pH do solo             |
| **cultura**   | —       | —      | —      | **Target (12 classes)**|

**Fonte:** [Kaggle — Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)  
**Amostras:** 2.196 | **Culturas:** 12 | **Split:** 80% treino / 20% teste

---

## 🤖 Modelo

```python
from sklearn.tree import DecisionTreeClassifier

clf = DecisionTreeClassifier(
    max_depth        = 6,
    min_samples_split= 10,
    criterion        = "gini",
    random_state     = 42
)
```

**Acurácia:** 96.4% no conjunto de teste  
**Variável mais importante:** Umidade (29.8% — Gini)

---

## 🌿 Culturas disponíveis

Arroz, Milho, Trigo, Feijão, Mandioca, Cana-de-açúcar, Café, Soja, Algodão, Banana, Maçã, Uva.

---

## 🛠 Dependências externas (CDN)

- [Chart.js 4.4.0](https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js)
- [Google Fonts — Syne + DM Mono](https://fonts.google.com)

Sem necessidade de `npm install` ou qualquer build step.

---

## 📚 Contexto educacional

Este projeto foi desenvolvido para demonstrar em aula o funcionamento de árvores de decisão em machine learning, conectando os conceitos teóricos (nós, folhas, critério Gini, profundidade) a uma aplicação prática e visual com dados reais de agronomia.
