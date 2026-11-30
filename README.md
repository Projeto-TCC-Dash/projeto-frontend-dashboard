# FinAI Dashboard — Frontend

Interface web da plataforma de inteligência financeira pessoal desenvolvida como Trabalho de Conclusão de Curso (Ciência da Computação — UVA, 2026), conectada à API do [backend](https://github.com/Projeto-TCC-Dash/projeto-backend-dashboard).

## Funcionalidades

- **Autenticação e BYOK**: login/cadastro por e-mail e senha, vínculo com Google OAuth 2.0, perfil financeiro e configuração da chave pessoal do Google Gemini.
- **Contas e Extratos**: gestão de contas bancárias, cartões e investimentos, importação de arquivos `.ofx` e `.csv`, edição manual e categorização em lote por IA.
- **Dashboard e Consultor IA**: métricas mensais com segregação de pagamento de faturas, evolução multi-mês, diagnóstico financeiro e consultor virtual em tempo real via streaming (SSE).
- **Orçamentos, Patrimônio e Fiscal**: tetos de gastos por categoria, alocação de carteira por macroclasses, triagem fiscal (IRPF/PJ) com OCR de comprovantes e exportação em CSV, XLSX e PDF.

## Stack

- **Framework**: Next.js 16 (App Router) e React 19
- **Linguagem & Estilo**: TypeScript (strict), Tailwind CSS v4, Shadcn UI / Base UI, Lucide Icons
- **Estado & Gráficos**: TanStack Query v5, Recharts, Lightweight Charts
- **Testes & Qualidade**: Vitest, React Testing Library, ESLint, Prettier

## Como Executar

### Pré-requisitos

- Node.js 20+ e `pnpm`
- API do backend em execução na porta `3000`

### 1. Variáveis de Ambiente

Copie o arquivo de exemplo para criar o `.env.local`:

```bash
cp .env.example .env.local
```

Variáveis definidas em [`.env.example`](.env.example):

```env
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
```

> O `next.config.ts` encaminha requisições de `/api/*` para o backend via `rewrites` em desenvolvimento.

### 2. Instalação e Execução

```bash
pnpm install
pnpm dev
```

A aplicação fica disponível em `http://localhost:3001`.

## Scripts Disponíveis

```bash
pnpm test        # Executa a suíte de testes (Vitest)
pnpm typecheck   # Verificação estática de tipos (tsc --noEmit)
pnpm lint        # Verificação com ESLint
pnpm format      # Formatação com Prettier
pnpm build       # Build de produção
```

## Escopo e Limitações

A entrada de transações depende de extratos `.ofx` e `.csv` exportados pelo usuário (sem sincronização automática via Open Finance). Os módulos de investimentos e planejamento fiscal atuam apenas como apoio organizacional e não substituem recomendações reguladas ou serviços contábeis formais.
