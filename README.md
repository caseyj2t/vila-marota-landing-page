# Vila Marota

![Vila Marota](img/marota3.JPG)

Landing page dedicada ao povoado de **Marota**, localizado em Pindobaçu, interior da Bahia, Brasil.

## Sobre o projeto

A **Vila Marota** é uma página institucional e turística criada para apresentar o povoado, sua comunidade e suas paisagens. O projeto reúne informações úteis para visitantes e moradores em uma experiência visual simples, responsiva e acessível.

O site permite conhecer:

- A localização do povoado e suas coordenadas;
- A rota para chegar até Marota pelo Google Maps;
- Avaliações da comunidade;
- Fotografias da vila e de seu cotidiano;
- As condições climáticas atuais da região;
- O endereço completo, que pode ser copiado com um clique.

Além de servir como cartão de visitas digital da Vila Marota, o projeto também funciona como uma demonstração de desenvolvimento web front-end com HTML, CSS e JavaScript puro.

## Funcionalidades

- Site responsivo para celulares, tablets e computadores;
- Interface disponível em português, inglês e espanhol;
- Preferência de idioma salva no navegador;
- Navegação com menu adaptado para dispositivos móveis;
- Consulta da temperatura, sensação térmica, umidade e condição do tempo;
- Animação de carregamento e efeitos de revelação ao rolar a página;
- Galeria de imagens com visualização ampliada em lightbox;
- Links para o Google Maps e abertura da rota;
- Botão para copiar o endereço;
- Recursos de acessibilidade, como foco visível, textos alternativos e mensagens para leitores de tela;
- Política de segurança de conteúdo (CSP) configurada no HTML.

## Tecnologias utilizadas

### Desenvolvimento

- **HTML5** para a estrutura semântica da página;
- **CSS3** para o layout, responsividade, temas visuais e animações;
- **JavaScript (ES6+)** para interações, internacionalização, clima e galeria;
- **Google Fonts** com a fonte Poppins.

### Serviços e APIs

- **Open-Meteo API** para dados meteorológicos em tempo real;
- **Google Maps** para localização, coordenadas e rotas;
- **localStorage** para guardar o idioma selecionado pelo visitante.

### Hospedagem

O projeto pode ser publicado em qualquer hospedagem estática. A pasta `docs` contém o arquivo `CNAME` utilizado para o domínio personalizado `vila-marota.vercel.app`.

## Estrutura do projeto

```text
vila-marota-landing-page/
├── docs/
│   └── CNAME
├── img/
│   ├── logomarota.png
│   ├── logomarota2.png
│   └── marota1.jpg a marota6.JPG
├── index.html
├── script.js
├── style.css
└── README.md
```

### Clima

O clima atual é obtido pela Open-Meteo a partir das coordenadas da Vila Marota:

- Latitude: `-10.7447334`
- Longitude: `-40.4473127`
- Fuso horário: `America/Sao_Paulo`

Caso a API esteja indisponível, o site apresenta uma mensagem de erro sem impedir o uso das demais funcionalidades.

### Idiomas

Os textos da página são definidos no objeto `translations`, no arquivo `script.js`. O idioma escolhido fica armazenado no navegador e é restaurado automaticamente nas próximas visitas.

## Implantação

Por não ter etapa de compilação, o projeto pode ser enviado diretamente para uma plataforma de hospedagem estática. Basta publicar os arquivos da raiz do projeto, com `index.html` como página inicial.

O repositório já possui o arquivo `docs/CNAME` para configuração de domínio personalizado em hospedagens compatíveis com o formato.
