# Next.js Starter Template

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwind-css" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Bun-F9F1F0?style=for-the-badge&logo=bun" alt="Bun">
</p>

> Um template inicial moderno e minimalista para projetos Next.js 16, desenvolvido com React 19, TypeScript e Tailwind CSS 4. Ideal para iniciar aplicações web com as melhores práticas e ferramentas atuais.

## 📋 Índice

- [Características](#-características)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Scripts Disponíveis](#-scripts-disponíveis)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Configurações](#-configurações)
- [Receitas (Recipes)](#-receitas-recipes)
- [Deploy](#-deploy)
- [Contribuição](#-contribuição)
- [Licença](#-licença)

## ✨ Características

- **Next.js 16** com App Router para roteamento moderno
- **React 19** com Server Components por padrão
- **TypeScript 5.9** com strict mode para segurança de tipos
- **Tailwind CSS 4** para estilização utility-first
- **ESLint** configurado para qualidade de código
- **Bun** como package manager rápido e eficiente
- Estrutura minimalista e expansível
- Sistema de recipes para adicionar funcionalidades comuns
- Memory bank para contexto persistente de IA

## 🔧 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Bun](https://bun.sh) (versão mais recente)
- Node.js 20+ (para compatibilidade)

## 🚀 Instalação

1. **Clone o repositório:**

```bash
git clone <repo-url>
cd nextjs-template
```

2. **Instale as dependências:**

```bash
bun install
```

3. **Inicie o servidor de desenvolvimento:**

```bash
bun dev
```

A aplicação estará disponível em [http://localhost:3000](http://localhost:3000).

## 📦 Scripts Disponíveis

| Comando | Descrição |
|---------|-----------|
| `bun dev` | Inicia o servidor de desenvolvimento |
| `bun build` | Cria a build de produção |
| `bun start` | Inicia o servidor de produção |
| `bun lint` | Executa o ESLint para verificação de código |
| `bun typecheck` | Executa verificação de tipos TypeScript |

## 📂 Estrura do Projeto

```
├── public/                  # Arquivos estáticos
│   └── .gitkeep
├── src/
│   └── app/                 # Next.js App Router
│       ├── layout.tsx       # Layout raiz da aplicação
│       ├── page.tsx         # Página inicial
│       ├── globals.css      # Estilos globais
│       └── favicon.ico      # Ícone do site
├── .kilocode/               # Contextos e recipes para IA
│   ├── recipes/            # Recipes para funcionalidades
│   └── rules/              # Regras e configurações
├── next.config.ts          # Configurações do Next.js
├── tsconfig.json           # Configurações do TypeScript
├── postcss.config.mjs      # Configurações do PostCSS (Tailwind)
├── eslint.config.mjs       # Configurações do ESLint
├── package.json            # Dependências e scripts
└── README.md               # Este arquivo
```

### Convenções de Nomenclatura

- **Componentes**: PascalCase (`Button.tsx`, `Header.tsx`)
- **Utilitários**: camelCase (`utils.ts`, `helpers.ts`)
- **Páginas/Rotas**: minúsculas (`page.tsx`, `layout.tsx`)
- **Diretórios**: minúsculas (`components/`) ou kebab-case (`api-routes/`)

## ⚙️ Configurações

### TypeScript (tsconfig.json)

O projeto utiliza TypeScript com strict mode habilitado:

- **Target**: ES2017
- **Módulo**: ESNext
- **Path alias**: `@/*` → `./src/*`
- **Strict**: true (verificação rigorosa de tipos)

### Tailwind CSS 4

O Tailwind CSS 4 utiliza configuração CSS-first. Os estilos globais estão em [`src/app/globals.css`](src/app/globals.css).

### ESLint

Configurado com `eslint-config-next` no formato flat config. Execute `bun lint` para verificar problemas de código.

### Next.js

Configurações personalizadas podem ser adicionadas em [`next.config.ts`](next.config.ts).

## 🍳 Receitas (Recipes)

O projeto inclui um sistema de recipes para adicionar funcionalidades comuns:

| Recipe | Descrição | Arquivo |
|--------|-----------|---------|
| Add Database | Adiciona persistência com Drizzle + SQLite | `.kilocode/recipes/add-database.md` |

### Como Usar uma Recipe

1. Leia o arquivo da recipe desejada
2. Siga as instruções passo a passo
3. Atualize o memory bank após implementar

## 🚢 Deploy

### Build de Produção

```bash
bun build
```

### Servidor de Produção

```bash
bun start
```

### Plataformas Recomendadas

- [Vercel](https://vercel.com) - Deploy nativo para Next.js
- [Netlify](https://netlify.com) - Deploy com configuração automática
- [Railway](https://railway.app) - Deploy com suporte a banco de dados
- [Docker](https://docker.com) - Containerização da aplicação

### Variáveis de Ambiente

Para funcionalidades adicionais (banco de dados, autenticação, etc.), crie um arquivo `.env.local`:

```bash
# Exemplo
DATABASE_URL=file:./dev.db
```

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -m 'Add nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<p align="center">
  Desenvolvido com ❤️ usando Next.js, React, TypeScript e Tailwind CSS
</p>
