# DataCivis — site institucional

Site estático (HTML + CSS, sem dependências) da **DataCivis Urban Systems Consultoria e Tecnologia Ltda.**

## Estrutura

```
index.html          página única (Sobre, Serviços, Portfólio, Sócios, Contato)
favicon.svg         ícone da aba / marca no cabeçalho
icon-white.svg      ícone do logo (branco), usado no destaque inicial
icon-coral.svg      ícone do logo (coral), para outros usos
datacivis-logo.svg / datacivis-logo.png  logo completo (fundo coral)

Todos os arquivos ficam na raiz do repositório (sem subpastas).
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `datacivis.github.io` ou `datacivis-site`).
2. Envie todos os arquivos desta pasta para a raiz do repositório (botão **Add file → Upload files**, ou `git push`).
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em um ou dois minutos o site estará em `https://<usuario>.github.io/<repositorio>/`.

### Domínio próprio (opcional)

Para usar, por exemplo, `www.datacivis.com.br`: informe o domínio em **Settings → Pages → Custom domain** (o GitHub cria um arquivo `CNAME`) e, no provedor do domínio, crie um registro `CNAME` apontando `www` para `<usuario>.github.io`.

## Editar o conteúdo

Todo o texto está em `index.html`, organizado por seções (`id="sobre"`, `id="servicos"`, `id="portfolio"`, `id="socios"`, `id="contato"`). As cores ficam no início do bloco `<style>` (`--coral`, `--yellow`).
