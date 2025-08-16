# Assinatura (Planos Espirituais Premium)

Base: coleção `assinaturas` (documento ID = email). Objetivo: liberar acesso a planos espirituais premium (Planos sazonais, Trilhas de Virtudes, Novenas guiadas).

Regras do Firestore garantem:

- Apenas usuários **logados** possam acessar a coleção;
    
- E que cada usuário só possa **ler seu próprio documento**, cujo **ID é igual ao seu e-mail** (`request.auth.token.email`).

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    match /assinaturas/{email} {
      allow read: if request.auth != null && request.auth.token.email == email;
      // Opcional: permitir escrita apenas pelo próprio usuário, se necessário
      // allow write: if request.auth != null && request.auth.token.email == email;
    }
  }
}
```

### ✅ Observações:
- `request.auth.token.email` acessa o e-mail do usuário autenticado pelo Firebase.



### 📄 Verificação de Assinatura

#### 🧩 **Descrição da Funcionalidade**

Após login: consultar `/assinaturas/{email}` e validar se `dataExpiracao > now()`. (No documento antigo usava `data`.)

Caso a assinatura esteja ativa, a interface do perfil do usuário deverá exibir uma **badge** indicando que ele é assinante. Caso contrário, deverá exibir uma **badge de “Não Assinante”** e um botão de **CTA** (call-to-action) para um link externo (por enquanto: `https://google.com.br`).

---

#### ✅ **Requisitos Funcionais**

- Após o login, consultar a coleção `assinaturas` com a chave igual ao e-mail do usuário logado.
- Buscar documento por email
- Verificar `dataExpiracao > now()`
- Flag `assinaturaAtiva` no estado do usuário
- Perfil:
  - Assinante: badge “Assinante Ativo” + lista de planos premium
  - Não Assinante: badge “Gratuito” + CTA “Desbloquear Planos Premium” (link placeholder)
            

#### 🔒 **Restrições de Segurança e Boas Práticas**
- Não crie nem modifique tabelas de banco de dados sem solicitação explícita.
- Não apague ou sobrescreva dados sem instrução clara.
- Toda variável sensível (como chaves de API, tokens ou URLs protegidas) deve ser armazenada em arquivos `.env` ou equivalente.
- Sempre perguntar antes de instalar bibliotecas externas ou adicionar dependências.
- Todas as operações que envolvam escrita ou leitura em banco de dados devem ser explicitamente solicitadas no prompt principal.
- Evitar comandos destrutivos ou irreversíveis, como `DELETE`, exceto sob instrução explícita.
- Assegure-se de não expor dados sensíveis no frontend.

#### 📌 **Orientações de Desenvolvimento Padrão**
- Separar hook `useAssinaturaStatus`
- Evitar chamadas redundantes (cache em contexto por sessão)
- Tratar estado intermediário (carregando / expirou)
- Preparar métrica simples: dias restantes