# Site thaysfernandes.com.br · estrutura

| Endereço | O que é | Arquivo |
| --- | --- | --- |
| `/` | Home: vitrine de produtos, sobre a Thays, lista VIP de cursos | `index.html` |
| `/app-guia-de-lavatorio/` | Página de vendas do Guia (App R$ 67 e PDF R$ 47) | `app-guia-de-lavatorio/index.html` |
| `/app-guia-de-lavatorio/es/` | Página em espanhol (US$ e €) | `app-guia-de-lavatorio/es/index.html` |
| `/app-guia-de-lavatorio/en/` | Página em inglês (US$ e €) | `app-guia-de-lavatorio/en/index.html` |
| `/links` | Link na bio (Instagram e TikTok) | `links/index.html` |
| `/app/` | App das alunas (login) | `app/` |

Redirecionamentos (`vercel.json`): `/guia`, `/es` e `/en` levam para as páginas novas; `/bio` leva para `/links`.

## Como subir
1. GitHub → repositório `tfernandes` → **Add file → Upload files**.
2. Arraste **tudo** que está dentro do zip (o `index.html`, o `vercel.json` e as pastas `app`, `app-guia-de-lavatorio`, `links`, `img`).
3. Se o GitHub perguntar, confirme que quer substituir os arquivos existentes. Apague as pastas antigas `es` e `en`, se existirem.
4. **Commit changes** na `main`. A Vercel publica em 1 ou 2 minutos.

## Novo produto na home
No `index.html`, procure o comentário `===== PRODUTOS =====`, copie um bloco `<a class="prod">` inteiro e troque link, imagem, nome, texto e preço.

## Preços e links de pagamento
Em cada página de vendas, procure `CONFIGURAÇÃO DE PREÇOS E LINKS`. Ali ficam os links da Hotmart por moeda, os preços e o cupom.
