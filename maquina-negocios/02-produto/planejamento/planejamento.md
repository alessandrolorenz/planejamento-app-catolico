# 📘 Documentação do Projeto — Vida Católica (Checklists Espirituais)

## 🧩 1. Problema

Católicos desejam constância em práticas espirituais (oração, sacramentos, leitura, caridade) mas perdem ritmo e visibilidade do progresso. Falta um hub simples para:
- Organizar práticas diárias e sazonais (Quaresma, Advento, Novenas)
- Acompanhar progresso (streaks, percentuais)
- Exportar / compartilhar planos impressos ou em PDF
- Diferenciar plano gratuito (básico) de planos premium (trilhas guiadas, virtudes, novenas estruturadas)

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

#### 📁 Catálogo de Práticas

- Consultar lista de **dimensões espirituais** (Oração, Liturgia, Estudo, Caridade, Virtudes...)
- Consultar lista de **práticas por dimensão**
- Ver detalhes da prática (descrição, tempo estimado, tags)

#### ✅ Checklists / Planos

- Criar checklist pessoal diário
- Adicionar/remover prática
- Reordenar práticas
- Clonar checklist (ex: criar variação de fim de semana)
- Consultar planos globais públicos (ex: Quaresma)
- Consultar planos premium (ex: Trilhas de Virtudes) – acesso condicionado a assinatura

#### ☁️ Armazenamento

- Ícones / ilustrações opcionais das práticas em Storage (futuro)
- Metadados de práticas e planos em Firestore
    

#### 📱 PWA

- Web + Mobile com cache básico (práticas e plano atual offline)

## 🧱 3. Modelagem de Dados

### 3.1 Dimensão

```json
{
	"id": "pre-escrita-tracado",
	"nome": "Pré-escrita e Traçado",
	"descricao": "...",
	"imagemUrl": "https://storage...",
	"ordem": 1
}
```

### 3.2 Prática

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

### 3.3 Checklist / Plano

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

- Checklists inteligentes (sugerir prática esquecida)
- Modos de foco (exibir só próxima prática)
- Favoritar práticas
- Templates de planos (Virtudes cardeais / teologais)
- Estatísticas: dias consecutivos, % completude semanal, prática mais ignorada
- Comentários pessoais / anotações espirituais
- Compartilhar plano (link leitura)
    
### 💬 Notificações e Experiência

- Aviso de expiração de assinatura
- Notificação de início de tempo litúrgico (ex: “Início da Quaresma amanhã”)
- Gamificação: “7 dias de constância!”, “30 dias em oração”, insígnias de virtudes