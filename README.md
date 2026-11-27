# futebol-posts

Mídias dos posts do Instagram **@resenhadofutk** (Resenha do FUT): histórias e curiosidades de futebol. Os arquivos daqui são públicos, porque o Instagram baixa os vídeos por link na hora de publicar.

## Fila de publicação (automática)

- `fila.json` guarda os itens e o status de cada um: `pendente`, `publicado`, `pausado` ou `erro`.
- `publicar.py` publica o próximo item `pendente`. É a mesma lógica do cinek-posts.
- Conta: @resenhadofutk, ID 17841424618386067 (já preenchido em `IG_USER`).
- O token vem da variável `IG_TOKEN` do ambiente de nuvem "Futebol". Nunca fica no repositório.
- **Para adicionar um vídeo:** só depois que o Klaus aprovar, faça push de uma pasta `videos/NN-slug/` com `video.mp4` (1080x1920, H.264/AAC, menos de 95 MB) e `legenda.txt`. Ela entra na fila sozinha, na ordem do nome da pasta.
- **Para segurar um item:** mude o status dele para `pausado` no `fila.json`.
