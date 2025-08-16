# 📘 Documentação do Projeto — Diversão em Papel

## 🧩 1. Problema

Você possui um conjunto de apresentações no **Canva**, organizadas por **categorias pedagógicas**. Cada apresentação contém **várias atividades**, que são exportadas como imagens **JPG**. Essas imagens serão armazenadas no **Firebase Storage** e servirão de base para a criação de **eBooks personalizados** com atividades educativas para crianças de 2 a 6 anos. O usuário poderá **selecionar** atividades de diferentes categorias e gerar um **PDF** pronto para impressão.

## ✅ 2. Requisitos

### 2.1. Funcionais

#### 🔒 Autenticação e Conta de Usuário

- Cadastro de novo usuário via **email/senha** (Firebase Auth)
- Login via **email/senha**
- Login via **Google**
- Consultar e **editar dados do usuário logado**
    - Nome
    - Senha
- Consultar status da **assinatura ativa** (sim/não)

#### 📁 Catálogo de Conteúdo

- Consultar lista de **categorias**
- Consultar lista de **atividades por categoria**

#### 📚 Gestão de eBooks

- Criar novo eBook (nome personalizado)
- Adicionar atividade a um eBook existente
- Remover atividade de um eBook
- Alterar ordem das atividades
- Clonar eBook existente
- Excluir eBook
- Consultar eBooks cadastrados

#### ☁️ Armazenamento

- Imagens das atividades hospedadas via **Firebase Storage**
- Cada atividade acessível via **URL pública**
    

#### 📱 Aplicação Web Progressiva (PWA)

- A aplicação deve funcionar como **Web e Mobile**, com suporte offline básico

## 🧱 3. Modelagem de Dados

### 3.1 Categoria

```json
{
	"id": "pre-escrita-tracado",
	"nome": "Pré-escrita e Traçado",
	"descricao": "...",
	"imagemUrl": "https://storage...",
	"ordem": 1
}
```

### 3.2 Atividade

```json
{
	"id": "f0eed885-7112-4b4d-b124-054821a54e44",
	"ordem": 1,
	"data": "2025-12-23T22:30:00",
	"categoria": "pre-escrita-tracado",
	"pasta": "imagens/pre-escrita-tracado",
	"arquivo": "1.jpg",
	"imagemUrl": "https://storage..."
}
```

### 3.3 eBook

```json
{
	"id": "3956fdee-4ef7-403a-bd35-d1d155dca974",
	"nome": "Atividades de Férias do João",
	"data": "2025-12-23T22:30:00",
	"atividades": [
		"f0eed885-7112-4b4d-b124-054821a54e44"
	]
}
```

### 3.4 Usuário

```json
{
	"id": "<gerado firebase auth>",
	"nome": "Leonardo Leitão",
	"email": "leonardomleitao@gmail.com",
	"provider": "google",
	"assinaturaAtiva": true
}
```


## 🔎 4. Sugestões de Funcionalidades Futuras

Essas sugestões não são obrigatórias no escopo atual, mas podem enriquecer a experiência do usuário:

### 🌟 Funcionalidades Complementares

- **Modo de visualização em grade** para seleção de atividades no eBook
- **Filtro por idade sugerida** nas atividades
- **Busca por palavra-chave**
- **Modelos prontos de eBooks** (templates)
- **Favoritar atividades** para acesso rápido
- **Exportar eBook em modo rascunho ou completo**
- **Estatísticas de uso** (quantos eBooks criados, atividades favoritas, etc.)
- **Sistema de comentários ou anotações internas nos eBooks**
- **Compartilhamento de eBooks com outros usuários (link privado)**
    
### 💬 Notificações e Experiência

- Aviso de **expiração de assinatura**
- Notificações sobre **novas atividades adicionadas**
- Gamificação: “Você criou seu primeiro eBook!”, “Parabéns por 100 atividades usadas!”