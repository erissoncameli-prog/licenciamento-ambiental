# Licenciamento Ambiental

## Continuidade entre contas e dispositivos (ler primeiro)

Este projeto é trabalhado com **duas contas do Claude** e em **três dispositivos** (Windows, Mac e
iPhone/sessões na nuvem). A conversa não passa de uma sessão para outra: o que vale é o que está no repositório.

- **Ao começar**: `git pull` e ler o `PROGRESSO.md` (estado atual e próximo passo).
- **Ao parar**, ou quando o usuário pedir "salva o progresso": atualizar o `PROGRESSO.md` (o que foi feito,
  o que ficou pela metade, próximo passo, decisões tomadas), depois commit e push na `main`.
- Regras e decisões permanentes vão para este `CLAUDE.md`. O `PROGRESSO.md` é o diário curto da passagem de bastão.

---

## O que é

Sistema de licenciamento ambiental: abertura e acompanhamento de processos, análise técnica, secretaria,
notificações e verificação pública de documentos (QR code).

## Stack

- Next.js 14.2 (App Router) + React 18 + TypeScript
- Tailwind CSS, lucide-react, sonner (toasts)
- Supabase (`@supabase/supabase-js` + `@supabase/ssr`), com realtime (`src/hooks/useRealtime.ts`)
- Formulários: react-hook-form + zod · PDF: jsPDF · QR: qrcode · Datas: date-fns

## Estrutura

- `src/app/` — páginas: `auth/login`, `dashboard`, `processos/novo`, `processos/[id]`, `analise`, `secretaria`,
  `admin`, `notificacoes`, `perfil`, `verificar`
- `src/components/layout/Sidebar.tsx`, `src/hooks/useAuth.ts`, `src/lib/supabase/client.ts`
- `src/types/database.ts` — tipos do banco (o cliente Supabase **não** usa o generic `Database`; foi removido de propósito
  no commit a68aa87)

## Como rodar

```
npm install
cp .env.example .env.local   # preencher NEXT_PUBLIC_SUPABASE_ANON_KEY
npm run dev
```

Nunca commitar `.env.local` nem chaves.
