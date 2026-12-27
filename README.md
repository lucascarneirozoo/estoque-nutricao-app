# Estoque · Nutrição Animal (app offline)

App web instalável (PWA) para lançar **saídas, entradas e contagens** do estoque do Setor de Nutrição Animal do Zoo de São Paulo, lendo as etiquetas QR. Funciona **sem internet**: os lançamentos ficam guardados no celular e são exportados para a planilha *Controle de Estoque* (aba APP).

Publicado em: https://lucascarneirozoo.github.io/estoque-nutricao-app/ (GitHub Pages, branch `main`, pasta raiz)

## Arquivos
| Arquivo | O que é |
|---|---|
| `index.html` | O app (telas, leitura do QR, lançamentos, exportação) |
| `produtos.js` | Cadastro de produtos, gerado da planilha. Atualizar quando o cadastro mudar |
| `equipe.js` | **Lista fixa da equipe** (quem pode ser usuário de um aparelho). Pode ser editada direto aqui no GitHub |
| `sw.js` | Service worker: guarda o app no celular para abrir offline. **Mudar `VERSAO` a cada atualização** |
| `msal-browser.min.js` | Biblioteca de login da Microsoft (MSAL 3.28.1, licença MIT) |
| `jsQR.js` | Biblioteca de leitura de QR (jsQR 1.4.0, licença Apache-2.0) |
| `manifest.webmanifest`, `icon-*.png`, `logo.png` | Instalação na tela inicial e identidade visual |
| `netlify.toml` | Configuração antiga do Netlify (não usada pelo GitHub Pages) |
| `.nojekyll` | Faz o GitHub Pages publicar os arquivos como estão |

## Alterar a equipe
1. Aqui no GitHub, abra `equipe.js` e clique no lápis (Edit).
2. Inclua ou apague nomes (um por linha, entre aspas, com vírgula no fim).
3. Clique em **Commit changes**. Em cerca de 1 minuto os celulares recebem a lista nova ao abrir o app com internet.
4. Para trocar o usuário de um aparelho: Ajustes ▸ código do responsável ▸ Desbloquear.

## Como atualizar
1. Alterar os arquivos (ex.: novo `produtos.js`) e aumentar `VERSAO` em `sw.js` e `APP_VERSAO` em `index.html`.
2. Enviar para a branch `main`. O GitHub Pages publica sozinho em cerca de 1 minuto.
3. Nos celulares, abrir o app com internet e tocar em **Atualizar** quando aparecer o aviso.

## Envio automático (OneDrive)
O app entra com a conta Microsoft (registro no Entra: `08079724-bb68-4a8b-8cf7-5fa77964af9a`, contas organizacionais e pessoais, permissão delegada `Files.ReadWrite.All`) e grava um arquivo `.csv` por envio na subpasta **Lancamentos app** da pasta compartilhada (`PASTA_LINK` em `index.html`). A planilha lê essa subpasta pelo Power Query (Dados ▸ Atualizar tudo). Para migrar para o OneDrive do Zoo, troque `PASTA_LINK` e o caminho da consulta na planilha.

**Um arquivo por mês:** uma vez por dia, cada celular junta os próprios arquivos em um só por mês (`<código do celular>_AAAA-MM.csv`). Os pequenos só vão para a lixeira do OneDrive depois de conferir que todas as linhas estão no arquivo do mês. Nenhum celular mexe nos arquivos de outro. Não apague o `000_modelo_nao_apagar.csv`.

**Faixa "lançamentos não enviados":** aparece no alto quando algo está parado no celular (envio falhou, login vencido, sem internet ou mais de 1 minuto de espera). Vermelha: tocar para enviar. Amarela: falta internet. Um envio travado é abandonado depois de 45 segundos e pode ser repetido, porque o mesmo `Id` conta uma vez só.

**Perfis:** vêm do app de dietas (Configurações ▸ Pessoas e perfis), no arquivo `Perfis do estoque.json` da pasta `Controle Estoque`, pelo nome do usuário do aparelho. O nome completo de cada pessoa também vem de lá e só aparece na tela: nos lançamentos e na planilha segue o nome de `equipe.js`. Formulador não vê a Contagem. Preparador não usa o Estoque. Sem perfil, ou sem o arquivo, o app faz tudo.

**Nota fiscal:** nas entradas sem número, o app pergunta uma vez ("Digitar a nota" ou "Sem nota") e nunca impede de salvar. Sem nota, o campo vai em branco.

**Calculadora:** ao tocar no campo de quantidade aparece o botão "Fazer conta". O resultado entra no campo como se tivesse sido digitado; a conta não é gravada nem vai para o CSV.

**Regras iguais no app e na planilha:**
- `Hora de início` é quando foi lançado; `Hora de conclusão` é o dia do movimento. Saída lançada para dias à frente já saiu do estoque físico: diante da contagem, vale a hora em que foi lançada.
- Lançamento desfeito continua com o mesmo `Id` e o movimento `Desfeito – …`, e deixa de contar em qualquer arquivo onde apareça.

## Formato de exportação
Primeira linha começando com `#` (identificação). Depois, uma linha por lançamento, campos separados por `;`:
`Id;Hora de início;Hora de conclusão;Email da conta Microsoft;Nome do celular;Produto;Contar em;Quantidade (já convertida para a unidade de contagem);Quem lançou;Movimento;Nota fiscal;Lançado como;Validade (AAAA-MM-DD)`
