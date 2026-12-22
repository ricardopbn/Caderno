# Caderno

App pessoal de notas e tarefas (inspirado no Evernote e no Amplenote), instalável no celular e funcionando sem internet.

- `index.html` — o app
- `sw.js` — guarda o app no aparelho para abrir offline
- `config.js` — endereço do projeto Supabase e chave pública (as regras RLS protegem os dados)
- `supabase/schema.sql` — tabela de notas, regras de acesso e bucket privado de imagens
