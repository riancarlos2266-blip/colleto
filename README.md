# Restaurante Colleto — site

Site do Restaurante Colleto (Rua Bahia, 1764 — Coester, Fernandópolis – SP).
Publicado em: https://riancarlos2266-blip.github.io/colleto/

## O que tem aqui

- `index.html` — a página do site (HTML, CSS e JS no mesmo arquivo).
- `cardapio.json` — o cardápio do dia (usado quando a planilha não está ligada).
- `atualizar.html` — página de apoio para atualizar o cardápio.
- `images/` — fotos do restaurante e dos pratos (WebP + JPEG).
- `robots.txt`, `sitemap.xml` — indexação no Google.

## Atualizar o cardápio todo dia

O jeito rápido é pela planilha do Google:

1. Abra a planilha do cardápio (Google Sheets).
2. Mude o prato do dia. Cada linha é um item com as colunas
   `secao`, `item`, `observacao`, `preco`, `destaque`.
   - `preco`: use `consulte` (os valores mudam conforme o dia).
   - `destaque`: `sim` para aparecer na lista de destaques do dia.
3. Salve. Abra o site e atualize a página — o cardápio já aparece novo.

Planilha do cardápio: https://docs.google.com/spreadsheets/d/19dzY6J8gxyq9s_LCBT51Njy0vuK7E--g5X-qwbuNBnc/edit
O ID dela já está em `CONFIG.sheetId`, no fim do `index.html`. A planilha está
compartilhada como “qualquer pessoa com o link pode ver” — se mudar isso, a
leitura pelo site para e ele volta para o `cardapio.json`.

Sem planilha ligada, o site lê o `cardapio.json` deste repositório.

## Publicar

O site está no GitHub Pages e publica sozinho a cada envio para a branch `main`.

## Trocar as fotos

Mantenha os mesmos nomes de arquivo em `images/` (`hero`, `fachada`, `salao`,
`balcao`, `buffet`, `externo`, `prato1`, `prato2`, `prato3`), em `.webp` e `.jpg`.
