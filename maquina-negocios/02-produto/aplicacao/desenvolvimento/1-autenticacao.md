### 🧩 Autenticação e Infraestrutura Firebase

Essa funcionalidade inicializa a base da aplicação "Vida Católica" (app de checklists espirituais) com integração ao Firebase. Abrange configuração de Authentication, Firestore e (futuramente) Storage para eventuais assets (ícones de práticas, imagens de planos litúrgicos). Implementa fluxo de cadastro/login (email/senha e Google), logout e edição/consulta dos dados do usuário.

### ✅ **Requisitos Funcionais**

- Configurar Firebase (Auth, Firestore, Storage)
- Implementar cadastro com email e senha
- Implementar login com email e senha
- Implementar login com conta Google - signInWithPopup
- Implementar logout
- Consultar dados do usuário autenticado
- Editar nome e senha do usuário logado
- Salvar/atualizar dados do usuário no Firestore:
    - `id` (mesmo id do firebase auth `uid`)
    - `nome`
    - `email`
    - `provider`

### ✅ **Requisitos Funcionais da Interface Base**

- Modo claro (dark mode opcional em backlog)
- Layout responsivo Web + Mobile
- Bottom navigation (MVP):
  1. **Checklists** – Lista de checklists / plano diário
  2. **Planos** – Planos sazonais (Quaresma, Advento, Novena) / premium
  3. **Perfil** – Dados do usuário e assinatura
- Header fixo com botão de menu (drawer futuro: recursos, blog, suporte)
- Template reutilizável (header + bottom nav)
- Área central rolável

### 🔒 **Restrições de Segurança e Boas Práticas**

- Nunca salvar senhas diretamente em Firestore
- Sempre usar `env` para credenciais do Firebase (como `apiKey`, `projectId`)
- Não criar coleções ou documentos que não foram explicitamente descritos
- Proteger as rotas que dependem de autenticação com verificação de token

### 📌 **Orientações de Desenvolvimento Padrão**

- Manter separação clara entre lógica de autenticação e UI
- Utilizar contexto (`AuthContext`) para centralizar estado do usuário
- Implementar carregamento (`loading`) e tratamento de erros na interface
- Validar os campos de e-mail e senha no front-end antes de enviar


# Regras de Segurança Firestore – Usuários

Aqui estão as **regras de segurança do Firestore** para permitir que **usuários autenticados** possam **ler e escrever apenas seus próprios documentos** dentro da coleção `usuarios`:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Regra para a coleção "usuarios"
    match /usuarios/{userId} {
      
      // Permitir leitura e escrita apenas se o ID do documento for igual ao UID do usuário autenticado
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### ✅ Explicação

- `request.auth != null`: usuário autenticado
- `request.auth.uid == userId`: isola dados pessoais

### 🔜 Próximos (fora deste escopo)
- Refresh de token automático
- Persistência de preferência de lembretes (notificações push) em subcoleção `/usuarios/{userId}/preferencias`
- Inclusão de campo `ultimaEntrada` para métricas de retenção