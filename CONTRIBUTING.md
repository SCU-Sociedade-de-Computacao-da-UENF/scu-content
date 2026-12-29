# Como contribuir

Você não precisa instalar nada.

## Passo a passo pelo navegador

1. Escolha o diretório e abra o `_template.md` dele. Clique em **Copy raw file** para copiar o modelo.
2. Volte ao diretório e clique em **Add file → Create new file**. Se o GitHub pedir, crie um *fork*.
3. Dê um nome ao arquivo, como `filipe-samuel.md`, cole o modelo e preencha.
4. Clique em **Commit changes** e depois em **Propose changes**.
5. Se tiver imagens, envie-as na mesma branch: abra a pasta `images` do diretório ou, se ela ainda não existir,
   use **Add file → Upload files** arrastando uma pasta `images/nome-do-arquivo`.
6. Abra o pull request. Uma verificação automática aponta o que precisar de correção.

Para corrigir algo, edite o arquivo na mesma branch: o pull request se atualiza sozinho.

## Nome do arquivo

Use só letras minúsculas sem acento, números e hífens. O nome vira o endereço da página.

- ✅ `filipe-samuel.md`
- ❌ `Filipe Samuel.md`, `joão.md`, `meu_tcc.md`

## Campos

Os campos ficam no topo do arquivo, entre duas linhas `---`.

- Não mude o nome dos campos nem crie novos.
- Deixe em branco os opcionais que não quiser usar.
- Se o texto tiver dois-pontos ou `#`, coloque-o entre aspas: `title: "Grafos: uma introdução"`.
- Escreva tags sem acento, em minúsculas e com hífen: `tags: [machine-learning, python]`.

## Texto

Abaixo dos campos, escreva em [Markdown](https://docs.github.com/pt/get-started/writing-on-github). O título já vem
do campo `title`, então comece as seções com `##`. Links precisam ser completos, começando com `https://`. HTML não
é aceito.

## Imagens

Coloque as imagens em `images/`, em uma pasta com o mesmo nome do seu arquivo:

```
alumni/
  filipe-samuel.md
  images/
    filipe-samuel/
      foto.jpg
```

- **Formatos:** JPG, PNG ou WebP
- **Tamanho:** até 2 MB cada. O [Squoosh](https://squoosh.app) reduz o arquivo sem instalar nada
- **Quantidade:** até 10 por página
- **Nos campos:** `photo: images/filipe-samuel/foto.jpg`
- **No texto:** `![Descrição da imagem](images/filipe-samuel/foto.jpg)`

Fotos de perfil ficam melhores quadradas (por exemplo, 600 × 600), e capas, na horizontal (por exemplo,
1600 × 900). Imagens hospedadas em outros sites não são aceitas.

## Antes de enviar

- Este repositório é público, e o histórico guarda até o que for apagado. Não publique e-mail pessoal, telefone,
  endereço nem dados sigilosos de pesquisa.
- Só publique textos e imagens que você tenha direito de usar.
- Peça autorização antes de incluir outras pessoas.
