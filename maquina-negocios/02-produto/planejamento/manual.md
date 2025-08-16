# Problema (Reformulado)

- Falta de constância em práticas espirituais diárias
- Dificuldade de visualizar progresso (sem métricas simples)
- Planos sazonais (Quaresma, Advento, Novena) dispersos em PDFs/folhas
- Necessidade de um checklist simples + exportável + sincronizado


# Requisitos

- Catálogo de dimensões espirituais (Oração, Liturgia, Estudo, Caridade, Virtudes...)
- Lista de práticas (tempo estimado, descrição, tags)
- CRUD de checklist diário pessoal
	- Criar (nome opcional)
	- Adicionar / remover prática
	- Reordenar
	- Clonar
- Planos públicos (ex: Quaresma) somente leitura
- Planos premium (virtu-des, novenas) condicionados a assinatura
- Registro de progresso diário + streak
- Exportar checklist/plano em PDF (checkboxes vazios)
- Autenticação (email/senha + Google)
- Perfil (nome, email, assinatura ativa)
- Alterar nome / senha
- PWA (offline básico: práticas + plano ativo)

# Modelagem (Nova)

1. Dimensão

```json
{
	"id": "pre-escrita-tracado",
	"nome": "Pré-escrita e Traçado",
	"descricao": "...",
	"imagemUrl": "https://storage...",
	"ordem": 1
}
```

2. Prática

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

3. Checklist / Plano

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

Ver arquivo `modelagem-checklists.md` para especificação estendida.

```json
{
	"id": "<gerado firebase auth>",
	"nome": "Leonardo Leitão",
	"email": "leonardomleitao@gmail.com",
	"provider": "google",
	"assinaturaAtiva": true
}
```