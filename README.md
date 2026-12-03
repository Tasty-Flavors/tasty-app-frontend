# Tasty-Flavors
Repositório de desenvolvimento do E-commerce Tasty Flavors.

## Ambientes

Cada ambiente tem as URLs do BFF e de autenticação, o token fixo e a chave de mocks em `ambientes/<ambiente>.env`.

| Ambiente | Rodar localmente | Gerar build |
| --- | --- | --- |
| dev | `npm run dev` | `npm run build:dev` |
| hml | `npm run dev:hml` | `npm run build:hml` |
| prod | `npm run dev:prod` | `npm run build:prod` (ou `npm run build`) |

Para valores só seus, como o token, crie `ambientes/<ambiente>.local.env`, que não vai para o git. Variáveis definidas no shell ou no CI têm prioridade sobre os arquivos. Depois de alterar um valor, reinicie o servidor ou refaça o build.

O token é embutido no JavaScript enviado ao navegador: mantenha-o vazio em produção.

Login e cadastro chamam o `tasty-auth-service` em todos os ambientes, mesmo com os dados do painel em mock. Para usar as telas sem o serviço rodando, coloque `NEXT_PUBLIC_USE_AUTH_MOCKS=true` em `ambientes/dev.local.env`.

## Deploy na Vercel

A Vercel detecta o Next.js e roda `npm run build`, que escolhe o ambiente sozinho:

| Deploy da Vercel | Ambiente usado |
| --- | --- |
| Production | `prod` |
| Preview (outras branches e PRs) | `hml` |

Os valores vêm de `ambientes/<ambiente>.env`. Variáveis `NEXT_PUBLIC_*` cadastradas no painel da Vercel têm prioridade sobre esses arquivos. Os serviços na Fly (BFF e `tasty-auth-service`) precisam liberar no CORS o domínio da Vercel (`*.vercel.app` ou o domínio próprio).
