### 📄 **MODELO DE PROMPT**

#### 🧩 **Descrição da Funcionalidade**

Desejo implementar uma funcionalidade de autenticação por e-mail e senha utilizando Firebase Authentication. O usuário deve ser capaz de se cadastrar, fazer login e logout de forma segura. A interface será simples, com campos de entrada e feedback visual sobre erros.

#### ✅ **Requisitos Funcionais**

- Permitir cadastro com e-mail e senha.
- Validar se e-mail já está em uso.
- Permitir login com e-mail e senha.
- Redirecionar usuário autenticado para a home.
- Permitir logout e redirecionamento para a tela de login.
    
#### 📁 **Pastas e Arquivos Permitidos**

```
/src/components/AuthForm.tsx
/src/services/firebase.ts
/src/pages/login.tsx
/src/pages/register.tsx
```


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