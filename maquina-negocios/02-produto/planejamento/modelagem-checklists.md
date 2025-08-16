## 📒 Modelagem – App Vida Católica (Checklists Espirituais)

### 🎯 Objetivo
Permitir que o usuário organize e acompanhe práticas espirituais diárias e planos sazonais (Quaresma, Advento, Novenas, Virtudes) através de checklists interativos, com progresso e exportação.

### 🧩 Entidades Principais

1. Dimensão Espiritual
2. Prática
3. Checklist (Plano)
4. Progresso Diário
5. Usuário
6. Assinatura (premium)

### 1. Dimensão
Agrupa práticas por eixo de vida espiritual.
```json
{
  "id": "oracao",
  "nome": "Oração",
  "descricao": "Práticas de oração pessoal e comunitária",
  "ordem": 1,
  "icone": "rosary"
}
```

### 2. Prática
Item atômico marcável.
```json
{
  "id": "terco_diario",
  "dimensaoId": "oracao",
  "titulo": "Rezar o Terço",
  "tipo": "repetitiva", // repetitiva | unica | sazonal
  "frequenciaSugestao": "daily",
  "tempoEstimadoMin": 20,
  "tags": ["mariana", "meditativa"],
  "descricao": "Ofereça intenções e reze os mistérios do dia",
  "referencia": "Rosário Mariano",
  "publico": "free" // free | premium
}
```

### 3. Checklist / Plano
Coleção ordenada de práticas.
```json
{
  "id": "plano_quaresma_2025",
  "titulo": "Quaresma – Disciplina Espiritual",
  "periodo": { "inicio": "2025-03-05", "fim": "2025-04-20" },
  "itens": [
    { "praticaId": "terco_diario", "ordem": 1, "descricao": "Rezar o terço completo" },
    { "praticaId": "lectio_evangelho", "ordem": 2, "descricao": "Meditar o Evangelho do dia" }
  ],
  "publico": "premium",
  "slug": "quaresma-2025"
}
```

### 4. Progresso Diário
Rastreamento do que foi marcado no dia.
```json
{
  "id": "uid_2025-03-10",
  "usuarioId": "uid",
  "data": "2025-03-10",
  "marcados": ["terco_diario", "lectio_evangelho"],
  "streakAtual": 5,
  "streakMax": 12
}
```

### 5. Usuário
```json
{
  "id": "uid",
  "nome": "João",
  "email": "joao@email.com",
  "assinaturaAtiva": true,
  "fusohorario": "America/Sao_Paulo",
  "criadoEm": "2025-08-15T12:00:00Z"
}
```

### 6. Assinatura
```json
{
  "email": "joao@email.com",
  "plano": "anual",
  "dataInicio": "2025-01-10T00:00:00Z",
  "dataExpiracao": "2026-01-10T00:00:00Z"
}
```

### 🔐 Estrutura Firestore (Proposta)
```
/usuarios/{userId}
  fusohorario, assinaturaAtiva
/usuarios/{userId}/progresso/{YYYY-MM-DD}
/dimensoes/{dimensaoId}
/praticas/{praticaId}
/checklists/{checklistId} (globais se públicos) OU /usuarios/{userId}/checklists/{checklistId}
/assinaturas/{email}
```

### 🔒 Regras (Esboço)
```
match /usuarios/{userId} {
  allow read, write: if request.auth != null && request.auth.uid == userId;
  match /progresso/{dia} {
    allow read, write: if request.auth != null && request.auth.uid == userId;
  }
  match /checklists/{cid} {
    allow read, write: if request.auth != null && request.auth.uid == userId;
  }
}
match /dimensoes/{id} { allow read: if true; }
match /praticas/{id} { allow read: if true; }
match /checklists/{cid} { allow read: if true; }
match /assinaturas/{email} { allow read: if request.auth != null && request.auth.token.email == email; }
```

### ✅ Fluxo Diário (Usuário)
1. Abre app → carrega práticas do checklist ativo (ex: plano diário)
2. Marca práticas concluídas → escreve em `/progresso/{data}`
3. Atualiza streak (comparar dia anterior)
4. Exibe percentuais (marcados / total)

### 📦 MVP Essencial
- Autenticação (email/senha + Google)
- Listar práticas por dimensão
- Checklist diário base (configurado manualmente ou default)
- Marcação + cálculo de progresso
- Streak simples
- Exportar checklist em PDF (texto + checkboxes)

### 🚀 Pós-MVP
- Planos sazonais públicos
- Novenas (contagem regressiva)
- Lembretes push
- Estatísticas (gráfico semanal)
- Gamificação (insígnias: 7, 30, 90 dias)

### 🧪 Edge Cases
- Mudança de fuso horário → recalcular streak
- Duplicar marcações (evitar: usar Set antes de persistir)
- Checklist vazio (exibir CTA para adicionar práticas)
- Dia sem progresso (não zera streak até dia seguinte? Definir política – padrão: zera se faltar 1 dia)

### 📊 Métricas Futuras
- taxaRetencao7d
- mediaPraticasMarcadasDia
- porcentagemPlanosPremiumUsados

---
Pronto para implementação incremental. Ajustar conforme feedback.
