### 📄 Exportar Checklists / Planos Espirituais

#### 🧩 **Descrição da Funcionalidade**

 Botão na tela de detalhe do Plano / Checklist permitirá exportar práticas espirituais (cada item com título + breve instrução + opcional imagem/ícone) para PDF A4 (vertical). Modal de carregamento: “Gerando seu Checklist...”. Ao concluir: download (desktop) ou compartilhamento (mobile).
#### ✅ **Requisitos Funcionais**

1. **Botão "Exportar PDF"**
  - Página: `client/src/pages/DetalhePlanoPage.tsx` (renomear quando existir)
  - Destaque visual (primário)
  - Posições: topo e final
        
2. **Geração do PDF**
  - Iterar itens do checklist (ordem)
  - Página: título do plano + data/período
  - Cada item: título, descrição curta, checkbox vazio
  - Opcional: ícone (SVG inline ou PNG) pequeno à esquerda
  - Biblioteca PDF (ex: jspdf + autotable) – confirmar dependência depois
        
3. **Processamento com Feedback**
  - Modal “Gerando seu Checklist...”
  - Fechar após criar blob
        
4. **Download/Compartilhamento**
  - Mobile: share sheet nativo
  - Desktop: download automático nome: `checklist_<slug>_<YYYY-MM-DD>.pdf`
        
5. **Mensagens de Erro**    
    - Falha: “Não foi possível gerar o PDF. Tente novamente.”
    
#### 📁 **Pastas e Arquivos Permitidos**

```
client/src/components/ebooks (pasta para os componentes)

client/src/pages/DetalheEBookPage.tsx (alterar)

client/src/contexts (criar contexto se necessário)
client/src/hooks (criar hooks se necessário)
```

Observação: dados de planos/checklists devem ser acessíveis globalmente (contexto ou query cache)

#### 🔒 **Restrições de Segurança e Boas Práticas**

- Não modifique arquivos fora dos listados acima.
- Não crie nem modifique tabelas de banco de dados sem solicitação explícita.
- Não apague ou sobrescreva dados sem instrução clara.
- Toda variável sensível (como chaves de API, tokens ou URLs protegidas) deve ser armazenada em arquivos `.env` ou equivalente.
- Sempre perguntar antes de instalar bibliotecas externas ou adicionar dependências.
- Todas as operações que envolvam escrita ou leitura em banco de dados devem ser explicitamente solicitadas no prompt principal.
- Evitar comandos destrutivos ou irreversíveis, como `DELETE`, exceto sob instrução explícita.
- Assegure-se de não expor dados sensíveis no frontend.

#### 📌 **Orientações de Desenvolvimento Padrão**

- Usar nomes claros e semânticos para variáveis e funções.
- Dividir responsabilidades entre componentes (ex: lógica de autenticação separada da UI).
- Comentar trechos de lógica complexa.
- Priorizar código limpo, reutilizável e organizado.
- Validar entradas do usuário sempre que aplicável.
- Preferir funções puras e evitar efeitos colaterais não controlados.
- Priorizar acessibilidade e compatibilidade responsiva na interface.

#### Informações sobre o Banco de dados

Coleção alvo proposta: `/usuarios/{userId}/checklists/{checklistId}`

- Regras atuais do Firestore

```
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /usuarios/{userId} {      
      allow read, write: if request.auth != null && request.auth.uid == userId;
    
    	match /ebooks/{ebookId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }

		match /assinaturas/{email} {
      allow read: if request.auth != null && request.auth.token.email == email;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
```


#### Modelo para Checklist / Plano

```json
{
  "id": "plano_quaresma_2025",
  "titulo": "Quaresma – Disciplina Espiritual",
  "periodo": { "inicio": "2025-03-05", "fim": "2025-04-20" },
  "itens": [
    { "praticaId": "terco_diario", "ordem": 1, "descricao": "Rezar o terço completo" },
    { "praticaId": "lectio_evangelho", "ordem": 2, "descricao": "Ler e meditar o Evangelho do dia" }
  ],
  "publico": "premium"
}
```