# Site da Jungle Degree

Site institucional estático (HTML + CSS puro, sem build nem dependências), bilíngue:
inglês na raiz, português de Portugal em `/pt/`. Responsável: JUNGLE DEGREE, LDA.

## Estrutura

| URL | Ficheiro |
|---|---|
| `/` e `/pt/` | `index.html`, `pt/index.html` (início) |
| `/gigabolt/` e `/pt/gigabolt/` | página do Gigabolt: Robot Army Run (Google Play, `com.jungledegree.gigabolt`) |
| `/gigabolt/privacy/` | política de privacidade do Gigabolt, EN e PT na mesma página (`#en`, `#pt`) |
| `/youtubegen/privacy/` | política de privacidade do youtubeGen (ecrã de consentimento OAuth da Google) |
| `assets/gigabolt/` | ícone, gráfico de destaque e capturas do Gigabolt (webp; `feature-1024.jpg` para `og:image`), tirados de `RunnerVsTower/docs/store/graficos/` |
| `/wild-pack/privacy/` (EN, PT em `pt/`) e `/stampeep/privacy/` | políticas antigas (Wild Pack foi um teste; Stampeep é o nome antigo do Gigabolt). Ficam no ar porque um app antigo no Play Console pode apontar para elas, mas fora do menu e do sitemap (as do Wild Pack com `noindex`). Não apagar sem confirmar no Play Console. |
| `404.html`, `robots.txt`, `favicon.ico`, `assets/` | resto |

`_src/` guarda os rascunhos antigos da política e `logo-source.png` o logótipo original
(ambos excluídos da publicação por `_config.yml`).

## Como editar

Abra os `index.html` e edite o texto. Os caminhos são relativos, por isso o site funciona
igual na raiz de um domínio ou num endereço `utilizador.github.io/repositório/` (exceto o
`404.html`, que usa caminhos absolutos e só fica certo com domínio próprio na raiz).
Ver localmente: `python -m http.server 8000` nesta pasta e abrir <http://localhost:8000>.
Ao mudar a política, altere a data e acrescente uma linha ao histórico de versões, nas duas línguas.

### Novo jogo

Convenção: `/<jogo>/` (página EN), `/pt/<jogo>/` (página PT) e `/<jogo>/privacy/` (política;
EN e PT na mesma página ou PT em `/<jogo>/privacy/pt/`). Copie `gigabolt/index.html` e
`pt/gigabolt/index.html`, adapte, ponha as imagens em `assets/<jogo>/` (webp, capturas a 540 px
de largura), acrescente um cartão em "Jogos" nos dois `index.html` iniciais e as páginas ao
`sitemap.xml`. Não invente avaliações, números de downloads nem prémios. O botão do Google Play é
texto + CSS (`.btn.store`), sem o selo oficial.

## Publicar no GitHub Pages

Repositório: `pesconi-jd/jungledegree-site` (**público**: o plano gratuito só serve Pages de repositórios públicos). Um push no `main` publica em <https://jungledegree.com> em poucos minutos. Passos da configuração inicial (já feitos):

1. Criar o repositório vazio no GitHub (sem README nem licença) e só então: `git push -u origin main`.
2. Settings > Pages > Source: **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O ficheiro `CNAME` (`jungledegree.com`) já está no repositório; em Pages > Custom domain confirmar `jungledegree.com`.
4. Esperar alguns minutos, ativar **Enforce HTTPS** quando disponível e abrir a política em janela anónima.

## DNS do domínio jungledegree.com na Squarespace (a configurar pelo utilizador)

- Registos `A` para o apex (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (opcionalmente `AAAA` do GitHub).
- `CNAME` para `www` apontando para `pesconi-jd.github.io`.
- Confirmar os valores na documentação atual do GitHub Pages. Remover registos `A`/`CNAME` antigos que conflitem.

## Endereços absolutos

Canonical, `og:url`, `og:image`, `hreflang`, `sitemap.xml` e `robots.txt` usam `https://jungledegree.com/`. Se o domínio mudar, alterar esses ficheiros e o `CNAME`.
