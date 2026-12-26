# AgendamentoPet: projeto Firebase

Estrutura
- `site/index.html`: site do cliente e acesso do médico volante (demonstração; será ligado ao banco).
- `site/painel/index.html`: painel interno da clínica (demonstração; a versão final virá do Vet Control).
- `firestore.rules`: regras de segurança do banco (público só cria pedidos; equipe com login lê e edita).
- `firebase.json`: configuração de hospedagem e banco.

## Passo a passo (no computador)

1. **Conta:** entre com uma conta Google em https://console.firebase.google.com.
2. **Criar projeto:** "Adicionar projeto". Nome: **AgendamentoPet**. O ID criado foi `agendamento-vetplus`. O ID NÃO pode ser trocado depois; o nome de exibição pode.
3. **Firestore:** Criação > Firestore Database > criar banco, modo de **produção**, região **southamerica-east1 (São Paulo)**. A região não muda depois.
4. **Authentication:** Começar > Método de login > **E-mail/senha** (ative).
5. **Hosting:** Criação > Hosting > Começar.
6. **App web:** Configurações do projeto > Seus apps > ícone `</>`. Copie os valores para `site/firebase-config.js`.
7. **Ferramentas:** instale o Node.js (nodejs.org), depois no terminal: `npm install -g firebase-tools` e `firebase login`.
8. **Ligar a pasta ao projeto:** dentro desta pasta, `firebase use --add` e escolha o projeto.
9. **Publicar regras e site:** `firebase deploy --only firestore:rules,hosting`. O endereço aparece no final.
10. **Primeiro usuário (master):** Authentication > Usuários > Adicionar usuário (e-mail e senha). Copie o UID. Em Firestore, crie o documento `users/<UID>` com: `nome` (texto), `role` = `master`, `ativo` = `true` (booleano).
11. **GitHub:** crie um repositório privado. Na pasta: `git init`, `git add .`, `git commit -m "primeira versão"`, depois os comandos que o GitHub mostra para `git push`.

## Perfis (campo `role` em `users`)
`master`, `gerente`, `recepcionista`, `auxiliar`, `medico_casa`, `volante` (o volante também precisa de `licenca` = `true`).

## Coleções
`users`, `pedidos`, `reservas`, `disponibilidade`, `tutores`, `pacientes`, `agenda`, `bloqueios`, `escalas`, `mensagens`, `lembretes`, `logs`.

## Como evitamos marcação duplicada
Cada marcação cria, no mesmo envio, um documento em `reservas` com o horário como identificador (por exemplo `sala3_2026-12-28_14:30`). Como só dá para criar se ainda não existe, dois clientes nunca ficam com o mesmo horário.

## O que exige o plano pago (Blaze, cobra só por uso)
- Busca segura do "Já sou cliente" (CPF + 4 últimos dígitos do telefone), feita por uma função no servidor.
- Lembretes automáticos 48h, 24h e 1h e atualização automática da disponibilidade.
Até lá, tudo roda no plano gratuito (Spark), com a lista de mensagens enviadas pelo WhatsApp da recepção.

## Aviso
As regras ainda não foram testadas contra dados reais. Antes de usar com clientes, teste com o emulador ou com contas de teste (o público não pode ler pedidos; o volante só vê os próprios).
