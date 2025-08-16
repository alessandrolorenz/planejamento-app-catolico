## ✅ Requisitos Funcionais

1. **Autenticação de Usuário**
    - Cadastro e login com email/senha.
    - Suporte a redefinição de senha.
    - Verificação de status de assinatura (ativa/inativa).
        
2. **Gerenciamento de Atividades**
    - Listagem de atividades por categoria.
    - Visualização de prévias (thumbnails) das imagens das atividades.
    - Marcação de favoritas e histórico de uso.
        
3. **Criação de eBooks Personalizados**
    - Seleção de múltiplas atividades.
    - Organização das atividades selecionadas (ordem, capa).
    - Exportação em PDF.
        
4. **Sistema de Categorias**
    - Cada atividade pertence a uma categoria (ex: letras e números, lógica, tesoura etc).
    - Navegação e filtro por categorias.
        
5. **Controle de Acesso**
    - Usuário só acessa atividades se possuir assinatura ativa.
    - Exibição de tela de bloqueio com CTA para assinar.
        
6. **Administração de Conteúdo (opcional para MVP)**
    - Painel interno para upload de novas imagens, atribuição de categorias e metadados.
    - Gerar/editar o JSON que mapeia as atividades.
        
7. **Funcionalidade PWA**
    - Funciona offline após carregamento inicial.
    - Instalação em dispositivos móveis como se fosse um app nativo.
        

## ❎ Requisitos Não Funcionais

- **Performance**: Otimizar carregamento de imagens com lazy-loading.
- **Segurança**: Regras de acesso no Firebase Security Rules.
- **Escalabilidade**: Organização do Storage e Firestore para fácil expansão de conteúdo.
- **Responsividade**: Layout adaptado para diferentes tamanhos de tela.
- **Acessibilidade**: Contrastes adequados, textos alternativos e navegação por teclado.
- **Cache Inteligente**: Via PWA — imagens cacheadas por 1 mês, fontes por 6 meses, dados dinâmicos priorizando rede.
    
## 🧱 Modelagem de Objetos (Proposta Inicial)

### 1. **Usuário**


```json
{
	"id": "user_abc123",
	"nome": "Maria Souza",
	"email": "maria@email.com",
	"assinaturaAtiva": true,
	"criadoEm": "2025-06-27T10:00:00Z"
}
```

### 2. **Categoria**


```json
{
	"id": "cat_letras_numeros",
	"nome": "Letras e Números",
	"descricao": "Atividades para reconhecer letras e números.",
	"ordem": 1
}
```

### 3. **Atividade**


```json
{
	"id": "atividade_001",
	"titulo": "Traçar a letra A",
	"categoriaId": "cat_letras_numeros",
	"idadeMinima": 3,
	"imagemUrl": "https://firebasestorage.googleapis.com/v0/b/...",
	"tags": ["coordenação motora fina", "letras"],
	"descricao": "Ajuda a criança a reconhecer e traçar a letra A."
}
```

### 4. **eBook**

```json
{
	"id": "ebook_001",
	"usuarioId": "user_abc123",
	"titulo": "Meu Primeiro eBook",
	"atividades": [
		{ "atividadeId": "atividade_001", "ordem": 1 },
		{ "atividadeId": "atividade_005", "ordem": 2 }
	],
	"criadoEm": "2025-06-27T11:00:00Z"
}
```