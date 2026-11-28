# Licenciamento Ambiental

## Continuidade entre contas e dispositivos (ler primeiro)

Este projeto é trabalhado com **duas contas do Claude** e em **quatro dispositivos** (Windows de casa, computador da
SEMA, Mac e iPhone/sessões na nuvem). Cada computador tem a **sua cópia**; o GitHub tem a oficial. A conversa não passa
de uma sessão para outra: o que vale é o que está no repositório.

**Regras de sincronização — o Claude segue sem o usuário precisar pedir:**
1. **Ao começar a sessão**: o aviso automático `.claude/hooks/sincronia.sh` diz se há novidades no GitHub ou trabalho
   local não enviado. Antes de qualquer outra tarefa: `git pull --rebase` (se houver alterações locais, `git stash` antes
   e `git stash pop` depois) e ler o `PROGRESSO.md`. Se houver commit ou alteração local sem enviar, contar ao usuário.
2. **Ao terminar cada tarefa**: lembrar o usuário de salvar e oferecer commit + push. Trabalho não enviado fica preso
   neste computador e os outros não o veem.
3. **Quando o usuário pedir "salva o progresso"** (ou avisar que os tokens estão acabando): atualizar o `PROGRESSO.md`
   (feito, pela metade, próximo passo, decisões, o que já foi aplicado no banco ou publicado), depois commit e push na `main`.
4. **Nunca encerrar uma sessão com trabalho sem push sem avisar o usuário.**

Regras e decisões permanentes vão para este `CLAUDE.md`. O `PROGRESSO.md` é o diário curto da passagem de bastão.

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
