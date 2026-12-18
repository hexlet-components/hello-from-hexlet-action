<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hello-from-hexlet-action">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Hello from Hexlet Action

[![CI](https://github.com/hexlet-components/hello-from-hexlet-action/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/hello-from-hexlet-action/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/hello-from-hexlet-action/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/hello-from-hexlet-action/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=hello-from-hexlet-action), образовательного проекта.

[Made with hello World JavaScript action repository](https://github.com/actions/hello-world-javascript-action).

## Зачем это нужно

Простейший GitHub Action: выводит строку `Hello from Hexlet!` и больше ничего.

Именно бесполезность здесь и есть смысл. В курсе по GitHub Actions его подключают к своему воркфлоу, чтобы разобраться, как экшены вообще подключаются, не отвлекаясь на то, что экшен делает.

Подключается так:

```yaml
- uses: hexlet-components/hello-from-hexlet-action@release
```

## Usage

```yaml
steps:
  - name: Checkout
    id: checkout
    uses: actions/checkout@v4

  - name: Print Hello from Hexlet
    uses: hexlet-components/hello-from-hexlet-action@release
```
