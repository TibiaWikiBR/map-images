# map-images
Repositório para publicar as imagens do Mapa do jogo Tibia.

## Publicação

A branch `main` só muda por pull request. Só quem tem permissão de escrita ou administração neste repositório passa na checagem e pode dar o merge. O merge é o que publica. O Tibia Wiki lê esta branch; ao entrar na `main`, o cache do jsDelivr dos arquivos alterados é limpo.

Um pull request que apaga um `.png` ou o `tiles.json` não passa. Substituir um arquivo no mesmo caminho pode. Push direto na `main`, force push e apagar a branch também não.

## ZIP do cliente

Cada push na `main` (ou um `workflow_dispatch` do workflow `publicar-minimap-zip`) regenera um ZIP só com `Minimap_Color_*.png` e `Minimap_WaypointCost_*.png`, na raiz do arquivo, e publica no release tag `minimap`.

Download estável (usado na página [Mapa](https://www.tibiawiki.com.br/wiki/Mapa) do wiki):

`https://github.com/TibiaWikiBR/map-images/releases/latest/download/minimap.zip`

Extraia o conteúdo na pasta `minimap` do cliente Tibia. O ZIP não inclui `minimapmarkers.bin`, `tiles.json`, `houses.json` nem outros metadados do repositório.
