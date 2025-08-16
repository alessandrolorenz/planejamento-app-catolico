### 📄 Prompt Base – Autenticação (App Vida Católica)

Implementar autenticação (Firebase Auth) para o app de checklists espirituais. Usuário cria conta, faz login, logout e é redirecionado para a página principal que exibirá seu checklist diário (placeholder inicial). Preparar estrutura para futura checagem de assinatura.

#### ✅ Requisitos Funcionais
- Cadastro com email/senha
- Validação de email existente
- Login email/senha
- Logout
- Redirecionar autenticado para /checklist
- Estado global do usuário (contexto)
- Placeholder `assinaturaAtiva` (false default)
    
#### 📁 Pastas e Arquivos Permitidos

```
/src/components/AuthForm.tsx
/src/services/firebase.ts
/src/pages/login.tsx
/src/pages/register.tsx
```


#### 🔒 Restrições de Segurança e Boas Práticas

- Não modifique arquivos fora dos listados acima.
- Não crie nem modifique tabelas de banco de dados sem solicitação explícita.
- Não apague ou sobrescreva dados sem instrução clara.
- Toda variável sensível (como chaves de API, tokens ou URLs protegidas) deve ser armazenada em arquivos `.env` ou equivalente.
- Sempre perguntar antes de instalar bibliotecas externas ou adicionar dependências.
- Todas as operações que envolvam escrita ou leitura em banco de dados devem ser explicitamente solicitadas no prompt principal.
- Evitar comandos destrutivos ou irreversíveis, como `DELETE`, exceto sob instrução explícita.
- Assegure-se de não expor dados sensíveis no frontend.

#### 📌 Orientações de Desenvolvimento Padrão

- Usar nomes claros e semânticos para variáveis e funções.
- Dividir responsabilidades (UI x lógica)
- Comentar trechos de lógica complexa.
- Priorizar código limpo, reutilizável e organizado.
- Validar email e senha (mín 6 chars)
- Preferir funções puras e evitar efeitos colaterais não controlados.
- Priorizar acessibilidade e compatibilidade responsiva na interface.