# 📋 Board App

Uma aplicação moderna de gerenciamento de issues/tarefas, desenvolvida com Next.js 16 e tecnologias de ponta para demonstrar conceitos avançados de React e Next.js.
<img width="1918" height="938" alt="image" src="https://github.com/user-attachments/assets/a5b54946-4451-4978-aa19-ccdd29d4beda" />

## 🎯 Sobre o Projeto

Projeto de estudos inspirado no **Feature Base**, um board de roadmap público. A aplicação explora funcionalidades avançadas do Next.js e do ecossistema React, permitindo criar, visualizar e interagir com issues através de likes e comentários, com uma experiência de usuário fluida e otimizada.

## 🚀 Tecnologias Utilizadas

- **[Next.js 16](https://nextjs.org/)** - Framework React com App Router
- **[React Query (TanStack Query)](https://tanstack.com/query)** - Gerenciamento de estado do servidor
- **[Drizzle ORM](https://orm.drizzle.team/)** - ORM TypeScript-first
- **[Better Auth](https://www.better-auth.com/)** - Biblioteca de autenticação
- **[Nuqs](https://nuqs.47ng.com/)** - Type-safe search params
- **[Biome](https://biomejs.dev/)** - Linter e formatter
- **TypeScript** - Tipagem estática
- **Docker** - Containerização do banco de dados

## 📚 Conceitos Aprendidos

### 1. **Partial Pre-Rendering (PPR)**
Implementação da nova funcionalidade experimental do Next.js que combina conteúdo estático e dinâmico na mesma página, permitindo que partes da página sejam pré-renderizadas enquanto outras são carregadas dinamicamente.

### 2. **Suspense API**
Utilização da Suspense API do React para gerenciar estados de carregamento de forma declarativa, melhorando a experiência do usuário com fallbacks visuais adequados.

### 3. **React Query com UI Otimista**
Gerenciamento de interações (likes e comentários) com:
- **Otimistic Updates**: Interface atualizada instantaneamente antes da confirmação do servidor
- **Cache inteligente**: Sincronização automática de dados entre componentes
- **Invalidação de queries**: Atualização reativa dos dados

### 4. **Parallel Routes**
Uso de rotas paralelas do Next.js para renderizar múltiplas páginas simultaneamente no mesmo layout, permitindo experiências de usuário mais complexas.

### 5. **Intercepting Routes para Modais**
Implementação de modais usando intercepting routes (`@modal/(.)issues/[id]`), permitindo que:
- URLs sejam compartilháveis
- Navegação direta ou via modal funcione perfeitamente
- Estado seja preservado adequadamente

### 6. **Geração Automática de Open Graph Images**
Criação dinâmica de imagens para compartilhamento em redes sociais usando a funcionalidade `opengraph-image.tsx` do Next.js.

### 7. **Search Parameters com Nuqs**
Gerenciamento type-safe de parâmetros de busca na URL, facilitando filtros e navegação com estado persistente.

## 📁 Estrutura do Projeto

```
board-app/
├── src/
│   ├── api/                    # Backend API com Hono
│   │   ├── auth.ts            # Configuração de autenticação
│   │   ├── db/                # Banco de dados e schemas
│   │   ├── middlewares/       # Middlewares da API
│   │   └── routes/            # Rotas da API (issues, comments, likes)
│   ├── app/                   # App Router do Next.js
│   │   ├── (board)/          # Grupo de rotas do board
│   │   ├── @modal/           # Parallel route para modais
│   │   ├── issues/           # Páginas de issues
│   │   └── api/              # API routes do Next.js
│   ├── components/           # Componentes reutilizáveis
│   ├── http/                 # Cliente HTTP para chamadas à API
│   └── lib/                  # Utilitários e configurações
├── docker-compose.yml        # Configuração do Docker
├── drizzle.config.ts        # Configuração do Drizzle ORM
└── biome.json               # Configuração do Biome
```

## 🛠️ Funcionalidades

- ✅ Autenticação de usuários
- ✅ Criar, editar e excluir issues
- ✅ Adicionar comentários em issues
- ✅ Sistema de likes com UI otimista
- ✅ Busca e filtros de issues
- ✅ Modais com URLs compartilháveis
- ✅ Imagens Open Graph dinâmicas
- ✅ Interface responsiva e moderna

## 🚦 Como Executar

### Pré-requisitos

- Node.js 18+ 
- Docker e Docker Compose

### Instalação

1. Clone o repositório
```bash
git clone <seu-repositorio>
cd board-app
```

2. Instale as dependências
```bash
npm install
```

3. Configure as variáveis de ambiente
```bash
# Crie um arquivo .env.local baseado no .env.example
cp .env.example .env.local
```

4. Inicie o banco de dados com Docker
```bash
docker-compose up -d
```

5. Execute as migrations
```bash
npm run db:migrate
```

6. (Opcional) Popule o banco com dados de exemplo
```bash
npm run db:seed
```

7. Inicie o servidor de desenvolvimento
```bash
npm run dev
```

8. Acesse [http://localhost:3000](http://localhost:3000)

## 📜 Scripts Disponíveis

```bash
npm run dev          # Inicia o servidor de desenvolvimento
npm run build        # Cria a build de produção
npm run start        # Inicia o servidor de produção
npm run lint         # Executa o linter
npm run db:migrate   # Executa migrations do banco
npm run db:seed      # Popula o banco com dados de exemplo
npm run db:studio    # Abre o Drizzle Studio
```

## 🎨 Destaques Técnicos

### React Query com Otimistic Updates

```typescript
const { mutate } = useMutation({
  mutationFn: toggleLike,
  onMutate: async () => {
    // Atualização otimista da UI
    await queryClient.cancelQueries(['issue'])
    const previousData = queryClient.getQueryData(['issue'])
    
    queryClient.setQueryData(['issue'], (old) => ({
      ...old,
      likes: old.isLiked ? old.likes - 1 : old.likes + 1,
      isLiked: !old.isLiked
    }))
    
    return { previousData }
  },
  onError: (err, variables, context) => {
    // Reverte em caso de erro
    queryClient.setQueryData(['issue'], context.previousData)
  }
})
```

### Intercepting Routes

A estrutura `@modal/(.)issues/[id]` permite que:
- Navegação interna abra um modal
- Acesso direto via URL abra a página completa
- Compartilhamento funcione corretamente
