# ☕ Café Manacá

Landing page responsiva desenvolvida para apresentar uma cafeteria regional em **São Bernardo do Campo**, com cardápio organizado por horários, produtos em destaque, venda de cafés em grãos e integração direta com o WhatsApp.

O projeto foi construído com foco em uma navegação simples, identidade visual acolhedora e facilidade para o cliente conhecer os produtos e iniciar um pedido.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsivo](https://img.shields.io/badge/Layout-Responsivo-6B8E6B?style=for-the-badge)

## 📌 Sobre o projeto

A proposta do Café Manacá é oferecer uma apresentação digital clara para uma cafeteria de bairro. A landing page reúne as principais informações que um cliente procura antes de visitar ou fazer um pedido:

- produtos em destaque;
- cardápio dividido por períodos do dia;
- cafés especiais em grãos;
- preços e descrições;
- horários de funcionamento;
- localização regional;
- contato direto pelo WhatsApp.

A identidade visual utiliza tons suaves de creme, terracota, verde e marrom, criando uma atmosfera artesanal e acolhedora.

## ✨ Funcionalidades

- Cabeçalho fixo com navegação entre as seções.
- Apresentação principal com chamada para o cardápio.
- Produtos mais pedidos com fotos, descrições e preços.
- Cardápio separado em café da manhã, brunch e café da tarde.
- Três opções de cafés em grãos:
  - Manacá Suave;
  - Mantiqueira Doce;
  - Cerrado Intenso.
- Botões individuais para solicitar cada café pelo WhatsApp.
- Informações de endereço e horários de atendimento.
- Botão flutuante de WhatsApp.
- Animações suaves durante a rolagem.
- Layout adaptado para celulares, tablets e computadores.
- Suporte à preferência de movimento reduzido do dispositivo.

## 🛠️ Tecnologias utilizadas

- **HTML5** para a estrutura e semântica da página.
- **CSS3** para identidade visual, responsividade e animações.
- **JavaScript** para efeitos de entrada e comportamento do cabeçalho.
- **Google Fonts** para as fontes Playfair Display, Ubuntu e Caveat.
- **Unsplash** para as imagens demonstrativas dos produtos e do ambiente.
- **WhatsApp Click to Chat** para iniciar pedidos com mensagens preenchidas.

O projeto não utiliza frameworks ou bibliotecas JavaScript externas.

## 📱 Responsividade

A página foi desenvolvida com abordagem responsiva e possui ajustes específicos para diferentes tamanhos de tela.

No celular, os elementos são reorganizados em uma única coluna, os botões mantêm uma área confortável para toque e o cardápio é simplificado para facilitar a leitura.

Em telas maiores, os conteúdos são distribuídos em grades, aproveitando melhor o espaço disponível sem comprometer a legibilidade.

## ⚡ Desempenho e experiência

Algumas decisões utilizadas para deixar a navegação mais leve:

- carregamento tardio das imagens abaixo da primeira seção;
- uso de `loading="lazy"` e `decoding="async"`;
- animações feitas apenas com `opacity` e `transform`;
- ausência de frameworks pesados;
- imagens externas redimensionadas por parâmetros de URL;
- suporte a `prefers-reduced-motion`;
- cabeçalho com efeito de transparência e desfoque durante a rolagem.

## 📂 Estrutura do projeto

```text
cafe-manaca/
├── index.html
└── README.md
```

Todo o CSS e o JavaScript estão organizados dentro do arquivo `index.html`, facilitando a publicação como página estática.

## 🚀 Como executar

1. Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/cafe-manaca.git
```

2. Entre na pasta do projeto:

```bash
cd cafe-manaca
```

3. Abra o arquivo `index.html` no navegador.

Também é possível utilizar uma extensão como **Live Server** no Visual Studio Code.

## 🌐 Publicação no GitHub Pages

1. Envie os arquivos para um repositório no GitHub.
2. Acesse **Settings** no repositório.
3. Entre na seção **Pages**.
4. Em **Build and deployment**, selecione a opção de publicação por branch.
5. Escolha a branch `main` e a pasta `/root`.
6. Salve e aguarde a geração do endereço público.

Depois da publicação, adicione o link do site na área **About** do repositório.

## 🔧 Personalização

As principais informações podem ser alteradas diretamente no `index.html`:

- nome da cafeteria;
- telefone dos links de WhatsApp;
- mensagens automáticas dos pedidos;
- endereço e horários;
- produtos, descrições e preços;
- fotos externas;
- cores definidas nas variáveis do `:root`;
- título, descrição e dados de compartilhamento do site.

## 🎯 Objetivo do desenvolvimento

Este projeto foi criado para praticar e demonstrar:

- criação de uma landing page comercial completa;
- organização de conteúdo voltado para conversão;
- responsividade sem frameworks;
- integração com canais de atendimento;
- construção de uma identidade visual consistente;
- cuidados básicos com acessibilidade, SEO e desempenho.

## 📄 Licença

Este projeto pode ser utilizado como referência de estudo e portfólio. Para utilização comercial, revise os dados, imagens, textos, direitos de uso e informações do estabelecimento.

## 👨‍💻 Autor

Desenvolvido por **Bruno Vieira Santos**.

[GitHub](https://github.com/bruunovsanttos)
