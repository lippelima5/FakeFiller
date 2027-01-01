<p align="center">
  <img src="icons/128.png" width="64" height="64" alt="">
</p>

<h1 align="center">Fake Filler Dev</h1>

<p align="center">Preencha formulários no Chrome com dados brasileiros de teste.</p>

<p align="center">
  <img src="https://img.shields.io/github/package-json/v/lippelima5/FakeFiller?label=vers%C3%A3o&amp;color=5145CD" alt="Versão do projeto">
  <img src="https://img.shields.io/badge/Chrome-120%2B-4285F4?logo=googlechrome&amp;logoColor=white" alt="Chrome 120 ou superior">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&amp;logoColor=white" alt="TypeScript">
</p>

![Cadastro de teste ao lado do Fake Filler Dev no modo Smart, com seis campos preenchidos e dois preservados](docs/fake-filler-dev.png)

O modo **Smart** aproveita o que você já digitou. No exemplo acima, ele usou o nome “Marina Costa” para criar o e-mail `marina.costa47@example.test` e a cidade “Curitiba” para completar o endereço.

## Como usar

Pressione <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> para preencher os campos vazios da página. A extensão gera os dados no navegador e não envia o formulário.

- **Só um campo ou formulário:** clique com o botão direito no campo e escolha **Fake Filler Dev → This Input** ou **This Form**.
- **CPF, CNPJ ou CNS:** em **Gerar um dado**, escolha o documento e copie o número de teste com dígitos verificadores válidos.
- **Regras próprias:** no modo **Custom**, defina um valor fixo ou um gerador por tipo de campo ou seletor CSS.

## Instalação

[Baixe o código-fonte](https://github.com/lippelima5/FakeFiller/archive/refs/heads/main.zip) e extraia o ZIP. Com [Node.js e npm](CONTRIBUTING.md#preparar-o-ambiente) instalados, abra um terminal na pasta `FakeFiller-main` e execute:

```sh
npm ci
npm run build
```

1. Abra `chrome://extensions` e ative o **Modo do desenvolvedor**.
2. Clique em **Carregar sem compactação** e selecione a pasta `dist` do projeto.
3. Recarregue as abas que já estavam abertas.

[Desenvolvimento e testes](CONTRIBUTING.md) · [Relatar um problema](https://github.com/lippelima5/FakeFiller/issues/new)
