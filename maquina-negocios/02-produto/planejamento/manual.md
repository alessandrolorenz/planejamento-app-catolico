# Problema

- Apresentações no CANVA
- As apresentações estão organizadas por categorias
- Dentro de cada apresentação temos várias atividades
- As atividades são exportadas via JPG
- Todas as categorias possuem nomes
- As atividades possuem índice (mas não tem nome)
- Criar eBooks personalizados com atividades de várias categorias
- Exportar eBooks via PDF para impressão


# Requisitos

- Armazenar as imagens na nuvem (URL acessível) - Firebase Storage
- Cadastrar as atividades em um JSON (não funcional)
- Cadastrar as categorias em um JSON (não funcional)
- Tornar nossa aplicação PWA (Web + Mobile)
- Consultar a lista de categorias
- Consultar as atividades por categoria
- Manter (CRUD) os eBooks
	- Criar um novo eBook - Informar o nome
	- Alterar um eBook existente - automática
		- Adicionar uma atividade no eBook selecionado
		- Remover uma atividade
		- Alterar a ordem das atividades
	- Excluir um eBook existente
	- Clonar um eBook existente
	- Consultar os eBooks cadastrados
- Consultar informações do usuário logado
	- Nome
	- Email
	- Assinatura Ativa (SIM/NÃO)
- Alterar as informações do usuário logado
	- Nome
	- Senha
- Cadastrar novo usuário - Firebase Auth/Firestore
- Login de usuário via email/senha - Firebase Auth
- Login de usuário via Google - Firebase Auth

# Modelagem

1. Model Categoria

```json
{
	"id": "pre-escrita-tracado",
	"nome": "Pré-escrita e Traçado",
	"descricao": "...",
	"imagemUrl": "https://storage...",
	"ordem": 1
}
```

2. Atividade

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

3. eBook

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

4. Usuário

```json
{
	"id": "<gerado firebase auth>",
	"nome": "Leonardo Leitão",
	"email": "leonardomleitao@gmail.com",
	"provider": "google",
	"assinaturaAtiva": true
}
```