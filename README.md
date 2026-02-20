# ⚖️ ATLAS FORENSE
### Sistema de Defesa Ambiental Estratégica

> **Sistema jurídico-técnico completo para defesa de autuados em infrações ambientais federais**  
> IBAMA · ICMBio · Lei 9.605/1998 · Decreto 6.514/2008 · LC 140/2011

---

## 🌐 Acesso Online

**→ [atlas-forense.github.io](https://atlas-forense.github.io)**

---

## 📦 Estrutura do Sistema

```
atlas-forense/
├── index.html          # Hub central — página inicial
├── roadmap.html        # Módulo 1: Roadmap das 12 fases processuais
├── peticao.html        # Módulo 2: Template de defesa administrativa
├── auditoria.html      # Módulo 3: Checklist interativo de auditoria
├── _config.yml         # Configuração GitHub Pages
├── .nojekyll           # Desativa Jekyll (arquivos HTML diretos)
└── README.md           # Este arquivo
```

---

## 📋 Os 3 Módulos

### Módulo 1 — Roadmap Completo (`roadmap.html`)
- 12 fases processuais do AIA à extinção da punibilidade
- Prazos legais vs. prazos reais praticados pelo IBAMA
- Documentos obrigatórios e frequentemente ausentes por fase
- Catálogo com 20 nulidades e taxas de êxito (base: 1.200+ acórdãos)
- Painel estatístico nacional (IBAMA · PGFN · INPE · TCU)
- Jurisprudência integrada: STF · STJ · TRF1 · TRF2 · TRF3

### Módulo 2 — Template de Defesa (`peticao.html`)
- Petição de defesa administrativa completa com campos editáveis
- 5 capítulos estruturados: qualificação, preliminares, mérito fático, mérito jurídico, requerimentos
- Blocos de jurisprudência integrados a cada argumento
- 6 variações por tipo de infração (abas interativas):
  - 🌲 Desmatamento / Supressão
  - 🔥 Queimada / Incêndio
  - 🐾 Fauna
  - 💧 Poluição
  - 🏞️ Unidades de Conservação
  - ⛏️ Mineração
- Tabela dos 15 documentos essenciais com fontes de obtenção

### Módulo 3 — Checklist de Auditoria (`auditoria.html`)
- **80+ pontos de verificação** em 8 módulos temáticos:
  - M1: Elementos formais do AIA (12 itens)
  - M2: Competência do órgão autuador (6 itens)
  - M3: Validade da notificação (5 itens)
  - M4: Base probatória (8 itens)
  - M5: Dosimetria da multa (6 itens)
  - M6: Prescrição (6 itens)
  - M7: Dívida Ativa e Execução Fiscal (6 itens)
  - M8: Estratégia geral (6 itens)
- **Diagnóstico automático** com estimativa de potencial defensivo
- Botões interativos OK / FALHA / N/A com contagem em tempo real
- Tabela de prioridade de arguição com taxas de êxito

---

## ⚙️ Como Hospedar no GitHub Pages

### Passo 1 — Criar o repositório
```
Nome sugerido: atlas-forense
Visibilidade: Public (necessário para GitHub Pages gratuito)
```

### Passo 2 — Fazer upload dos arquivos
```bash
# Via Git (recomendado)
git init
git add .
git commit -m "ATLAS FORENSE v2.1 — deploy inicial"
git remote add origin https://github.com/SEU_USUARIO/atlas-forense.git
git push -u origin main
```

### Passo 3 — Ativar GitHub Pages
```
Repositório → Settings → Pages → Source: Deploy from branch
Branch: main / (root) → Save
```

### Passo 4 — Acessar o link
```
https://SEU_USUARIO.github.io/atlas-forense/
```
*(Disponível em 2-5 minutos após o push)*

---

## 📚 Base Legal

| Norma | Descrição |
|-------|-----------|
| Lei 9.605/1998 | Lei de Crimes Ambientais |
| Decreto 6.514/2008 | Infrações e sanções administrativas |
| LC 140/2011 | Competências federativas |
| Lei 9.784/1999 | Processo Administrativo Federal |
| Lei 6.830/1980 | Lei de Execução Fiscal |
| Lei 12.651/2012 | Código Florestal |
| STF Tema 606 | Prescrição intercorrente administrativa |
| STF SV 21 | Vedação de depósito prévio para recurso |
| STJ Súmula 393 | Exceção de pré-executividade |

---

## ⚖️ Aviso

Este sistema é uma ferramenta de apoio técnico-jurídico destinada a **advogados e engenheiros ambientais** com formação especializada. As estatísticas são estimadas com base em análise de jurisprudência e não garantem resultado em caso específico. O uso sem adequada qualificação profissional pode resultar em danos ao cliente.

---

*ATLAS FORENSE v2.1 — Fevereiro 2026*
