### 🧩 Autenticação e Infraestrutura Firebase

Essa funcionalidade inicializa a base da aplicação “Diversão em Papel” com integração completa ao Firebase. Ela compreende a configuração dos serviços essenciais (Authentication, Firestore e Storage) e a implementação do fluxo de autenticação de usuários por email/senha e Google. Além disso, permite logout, e edição/consulta dos dados do usuário logado.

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

- Aplicação no **modo claro** (sem suporte a dark mode)
- Interface responsiva, com **layout unificado para mobile e desktop**
- **Bottom navigation fixo** com três abas:
    1. **Home** – Página inicial da aplicação  (Tela VAZIA - Não será implementada agora)
    2. **eBooks** – Lista de eBooks criados pelo usuário (Tela VAZIA - Não será implementada agora)
    3. **Perfil** – Dados e configurações do usuário
- **Header fixo** no topo com:
    - Botão “menu” (ícone de três listas/hambúrguer) que abre um **drawer lateral**
    - O drawer conterá apenas estrutura inicial (sem conteúdo funcional neste momento)
- **Template visual reutilizável** com header + bottom navigation para todas as páginas
- Layout com bom espaçamento, tipografia clara e design amigável
- Suporte a rolagem de conteúdo entre o header e o footer (área central)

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


# Alterações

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

### ✅ Explicação:

- `request.auth != null`: garante que o usuário esteja autenticado.
- `request.auth.uid == userId`: garante que o usuário só possa acessar o documento cujo ID é igual ao seu `uid` (ID retornado pelo Firebase Auth).