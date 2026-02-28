# Calculadora de Classificação • MOBIT/RCR (2026)

Aplicação web simples (HTML/CSS/JS) para **calcular valores** por tipo de classificação e acompanhar **meta do mês** com um **semáforo único** (mês).  
Feita para uso interno/operacional, com foco em praticidade e clareza.

> **Criado por:** Lucas Pires Albuquerque • **Ano:** 2026

---

## ✨ Funcionalidades

- **Cálculo automático (R$)** por categoria:
  - Registro com digitação de placa
  - Registro já com placa (confirmar)
  - Demais motivos de anulação
  - Motivos 105 e 501
- **Valores unitários editáveis** (R$) e com persistência via **LocalStorage**
- **Meta diária + dias úteis do mês + dias trabalhados**
- **Semáforo do mês (1 só)**:
  - 🟢 Meta batida
  - 🟡 Quase lá (somente se o mês ainda estiver em andamento)
  - 🔴 Abaixo da meta
- **Mês fechado**:
  - Quando `dias trabalhados = dias úteis` → **remove amarelo** (fica só 🟢/🔴)
  - Mostra aviso de **“MÊS FECHADO”** quando não dá mais pra bater a meta
- **Gate de preenchimento**:
  - Resultados só aparecem quando todos os campos obrigatórios forem preenchidos
  - Mostra lista do que está faltando
- **Trava de dias trabalhados**:
  - `dias trabalhados` não pode passar de `dias úteis do mês`

---

## 🧩 Como usar

1. Abra a página no navegador.
2. Preencha:
   - **Meta diária**
   - **Dias úteis do mês**
   - **Dias úteis já trabalhados**
   - **Quantidade** em cada categoria (0 conta como preenchido)
3. (Opcional) Ajuste os **valores unitários**
4. Veja os resultados de **Total (R$)**, **Produção** e o **Semáforo do mês**.

---

## 💾 Persistência (LocalStorage)

A aplicação salva automaticamente no navegador:
- Valores unitários
- Meta/dias informados

> Para “zerar”:
- Use **Resetar padrão** (valores unitários)
- Use **Limpar quantidades** (quantidades digitadas)

---

## ▶️ Rodar localmente

### Opção 1: Abrir direto
Basta abrir o arquivo `index.html` no navegador.

### Opção 2: Servidor local (recomendado)
No VS Code, use uma extensão como **Live Server**:
1. Instale a extensão
2. Clique com o botão direito no `index.html`
3. **Open with Live Server**

Ou via terminal (Python):
```bash
python -m http.server 5500
