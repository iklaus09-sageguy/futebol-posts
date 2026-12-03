# futebol-posts

Mídias dos posts do Instagram **@resenhadofutk** (Resenha do FUT): histórias e curiosidades de futebol. Os arquivos daqui são públicos, porque o Instagram baixa os vídeos por link na hora de publicar.

## Fila de publicação (automática)

- `fila.json` guarda os itens e o status de cada um: `pendente`, `publicado`, `pausado` ou `erro`.
- `publicar.py` publica o próximo item `pendente`. É a mesma lógica do cinek-posts.
- Conta: @resenhadofutk, ID 17841424618386067 (já preenchido em `IG_USER`).
- O token vem da variável `IG_TOKEN` do ambiente de nuvem "Futebol". Nunca fica no repositório.
- **Para adicionar um vídeo:** só depois que o Klaus aprovar, faça push de uma pasta `videos/NN-slug/` com `video.mp4` (1080x1920, H.264/AAC, menos de 95 MB) e `legenda.txt`. Ela entra na fila sozinha, na ordem do nome da pasta.
- **Para segurar um item:** mude o status dele para `pausado` no `fila.json`.

## Carrosséis (instruções para o Claude Code)

Só suba quando o Klaus aprovar o carrossel.

1. **Onde:** clone `iklaus09-sageguy/futebol-posts` e crie a pasta `carrosseis/NNN-slug/`. Exemplo: `carrosseis/001-maiores-artilheiros/`. Numere em sequência (001, 002...); a fila segue a ordem do nome.
2. **O que vai na pasta:**
   - As imagens na ordem em que devem aparecer: `01.jpg`, `02.jpg`... de **2 a 10 itens**. Um item também pode ser vídeo (`03.mp4`).
   - `legenda.txt` com o texto do post e as hashtags. Ponha os créditos das fotos aqui quando a licença exigir (CC BY / CC BY-SA).
3. **Formato das imagens:**
   - Só **JPEG**. PNG ou WebP devem ser convertidos antes.
   - Todas do **mesmo tamanho**, de preferência **1080x1350** (4:5) ou 1080x1080.
   - Cada uma com **menos de 8 MB**.
   - Nomes sem espaço nem acento.
4. **Como subir:** `git add carrosseis/NNN-slug && git commit && git push` na branch `main`. O autor do commit tem de ser `iklaus09-sageguy` com o e-mail noreply do GitHub.
   - Não mexa no `fila.json`: o `publicar.py` acrescenta a pasta sozinho na próxima execução.
   - Teste o link de uma imagem: `https://raw.githubusercontent.com/iklaus09-sageguy/futebol-posts/main/carrosseis/NNN-slug/01.jpg` precisa responder 200.
5. **Ordem e horário:** sai 1 post por dia, ao meio-dia. Um dia é vídeo, no outro carrossel, conferindo o último post do Instagram. Dentro de cada tipo, a ordem segue o nome da pasta. Se faltar o tipo da vez, sai o outro.
6. **Não ligue nem rode a rotina "Postagem Futebol" sem o OK do Klaus.**
