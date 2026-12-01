# TechERP

Sistema de gestão para pequenas lojas com ponto de venda, estoque, assistência técnica, relatórios e controle de produção 3D. Esta distribuição inclui o código e as migrações para iniciar um banco vazio.

## Executar localmente

1. Use Node compatível com o projeto e a versão do pnpm indicada em package.json.
2. Crie um banco PostgreSQL vazio. Copie .env.example para .env.local e ajuste DATABASE_URL para esse banco.
3. Execute pnpm install --frozen-lockfile e pnpm db:migrate.
4. Em um terminal interativo, execute pnpm admin:create para criar seu próprio administrador.
5. Execute pnpm dev e abra http://localhost:3000.

Para desenvolvimento, use pnpm typecheck e pnpm test. Configure TEST_DATABASE_URL com um banco separado para testes de integração.
