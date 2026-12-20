# Estoque · Nutrição Animal (app offline)

App web instalável (PWA) para lançar **saídas, entradas e contagens** do estoque do Setor de Nutrição Animal do Zoo de São Paulo, lendo as etiquetas QR. Funciona **sem internet**: os lançamentos ficam guardados no celular e são exportados para a planilha *Controle de Estoque* (aba APP).

Publicado em: https://lucascarneirozoo.github.io/estoque-nutricao-app/ (GitHub Pages, branch `main`, pasta raiz)

## Arquivos
| Arquivo | O que é |
|---|---|
| `index.html` | O app (telas, leitura do QR, lançamentos, exportação) |
| `produtos.js` | Cadastro de produtos, gerado da planilha. Atualizar quando o cadastro mudar |
| `sw.js` | Service worker: guarda o app no celular para abrir offline. **Mudar `VERSAO` a cada atualização** |
| `jsQR.js` | Biblioteca de leitura de QR (jsQR 1.4.0, licença Apache-2.0) |
| `manifest.webmanifest`, `icon-*.png`, `logo.png` | Instalação na tela inicial e identidade visual |
| `netlify.toml` | Configuração antiga do Netlify (não usada pelo GitHub Pages) |
| `.nojekyll` | Faz o GitHub Pages publicar os arquivos como estão |

## Como atualizar
1. Alterar os arquivos (ex.: novo `produtos.js`) e aumentar `VERSAO` em `sw.js` e `APP_VERSAO` em `index.html`.
2. Enviar para a branch `main`. O GitHub Pages publica sozinho em cerca de 1 minuto.
3. Nos celulares, abrir o app com internet e tocar em **Atualizar** quando aparecer o aviso.

## Formato de exportação
Primeira linha começando com `#` (identificação). Depois, uma linha por lançamento, campos separados por `;`:
`Id;Hora de início;Hora de conclusão;Email;Nome do celular;Produto;Contar em;Quantidade;Quem lançou;Movimento;Nota fiscal`
