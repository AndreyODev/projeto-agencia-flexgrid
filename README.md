# Projeto Agência (Flexbox e Grid)

Landing page estática de uma agência digital fictícia ("Agência Fake"), feita com HTML e CSS como exercício de layout com **Flexbox** e **CSS Grid**.

## O que a página contém

- Cabeçalho com logo e menu (Home, Sobre Nós, Serviços) e botão "Fale conosco"
- Seção de destaque "Agência Digital" com chamada "Contrate agora" e imagem
- Seção "O que podemos fazer pelo seu negócio": Desenvolvimento de Sites, Desenvolvimento de Apps e Marketing
- Rodapé com botão de WhatsApp

O CSS usa `display: flex` e `display: grid` e inclui uma regra responsiva (`@media`, até 1005 px). Os links do menu são provisórios (apontam para `#`).

## Estrutura

```text
.
├── index.html
├── css/style.css
└── img/            # Imagens e ícones
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. As fontes são carregadas do Google Fonts.

## Tecnologias

HTML5 e CSS3.
