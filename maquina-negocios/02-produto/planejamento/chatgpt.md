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
    
## ✅ Requisitos Funcionais (Revisado)

1. Autenticação de Usuário
	- Cadastro / login (email + senha)
	- Redefinição de senha
	- Status de assinatura (ativa/inativa)
2. Catálogo de Práticas
	- Listar por dimensão espiritual
	- Ver detalhes (tempo, descrição, tags)
	- Favoritar (pós-MVP)
3. Checklists / Planos
	- Criar checklist diário pessoal
	- Adicionar/remover/reordenar práticas
	- Clonar checklist
	- Consumir planos públicos (Quaresma, Advento)
	- Acessar planos premium (Virtudes, Novenas guiadas)
	- Exportar PDF
4. Sistema de Dimensões
	- Navegação por dimensão
	- Filtro por tags
5. Controle de Acesso
	- Bloqueio de planos premium sem assinatura
	- CTA de upgrade
6. Administração (futuro)
	- Upload/import de práticas
	- Criar planos globais
7. PWA
	- Offline básico (plano ativo + práticas)
	- Instalação mobile

## ❎ Requisitos Não Funcionais

- Performance: cache de práticas / lazy import
- Segurança: regras Firestore rígidas por usuário
- Escalabilidade: estrutura plana para práticas, índices por dimensão
- Responsividade: mobile-first
- Acessibilidade: foco, contraste, ARIA
- Cache Inteligente: estratégias de stale-while-revalidate para plano ativo

## 🧱 Modelagem de Objetos (Resumo)

Ver `modelagem-checklists.md` para versão completa.

### Usuário
```json
{ "id": "uid", "nome": "Maria", "email": "maria@ex.com", "assinaturaAtiva": true }
```

### Dimensão
```json
{ "id": "oracao", "nome": "Oração", "ordem": 1 }
```

### Prática
```json
{ "id": "terco_diario", "dimensaoId": "oracao", "titulo": "Rezar o Terço", "frequenciaSugestao": "daily" }
```

### Checklist
```json
{ "id": "plano_quaresma_2025", "titulo": "Quaresma – Disciplina", "itens": [{"praticaId": "terco_diario", "ordem":1}] }
```