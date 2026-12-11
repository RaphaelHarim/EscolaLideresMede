# Escola de Líderes MEDE e RPG de Aurhen

Este repositório reúne dois projetos que usam Supabase como banco e autenticação.

## Escola de Líderes MEDE

Site da escola de líderes da MEDE, feito em HTML, CSS e JavaScript, na pasta `escola-lideres-site_2/`.

- Acesso com nome e senha de 4 números
- Módulos do curso com lançamento de notas e presença
- Boletim do aluno, com as notas separadas por situação em cada módulo
- Scripts em Python na pasta `sql/` para gerar o conteúdo dos módulos

## RPG de Aurhen

Portal do jogador e do mestre para uma mesa de RPG, na raiz do repositório.

- Criação de personagem e ficha
- Mesa, mapa, rolagem de dados e codex com o conteúdo do mundo
- Área do mestre

Stack: Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion e Supabase.

## Rodar o portal localmente

```bash
npm install
npm run dev
```

Crie um `.env.local` com `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY` do seu projeto Supabase e abra http://localhost:3000.
