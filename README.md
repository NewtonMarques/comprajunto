# CompraJunto 4.0 — GitHub Pages

Lista de compras com prioridades, preços, links de lojas, listas independentes, status (a comprar/comprado/negado), filtros, totais e backups em JSON.

## Versão publicada
URL esperada após ativar GitHub Pages: https://newtonmarques.github.io/comprajunto/

Configurar em **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save**.

## Armazenamento e privacidade

Esta versão estática usa **localStorage**. Os dados são salvos somente no navegador de cada aparelho e **não são sincronizados** entre dispositivos.
Para transferir listas, use Exportar backup (JSON) e Importar no outro navegador.
**Não envie arquivos JSON de compras ao repositório público.**

O botão de busca automática de prévia de anúncios depende do servidor Python do Termux e não funciona no GitHub Pages. As ofertas podem ser preenchidas manualmente.

Para compartilhar a mesma lista em tempo real, é preciso um backend com autenticação, como o servidor Python acessível por Cloudflare Tunnel ou um serviço de banco de dados.

## Publicação

Arquivos estáticos na raiz da branch main, sem necessidade de build.
