O projeto é composto por vários componentes interligados que trabalham juntos para fornecer uma solução eficaz de gestão humanitária. A seguir, detalhamos os principais elementos da arquitetura do projeto:

## Informação
### 📊 Dashboard
- **Plataforma**: Power BI

Utilizamos o Power BI para criar um dashboard interativo que reflete as principais informações coletadas e processadas pela nossa plataforma. O dashboard oferece uma visão abrangente e em tempo real dos dados relacionados à gestão humanitária, permitindo que os usuários tomem decisões informadas e ajam de forma eficaz em situações de crise.

## Plataforma
### 🖥️ Frontend
- **Framework**: ReactJS
- **Bibliotecas de UI**: MUI (anteriormente conhecida como Material-UI)
- **Bundler**: Vite
- **Gerenciamento de Estado**: React Query (Tanstack)
- **Linguagem**: TypeScript

O frontend foi construído com ReactJS e TypeScript, uma poderosa combinação que oferece tipagem estática e outros recursos avançados de programação para garantir um código mais robusto e menos propenso a erros. Para garantir uma UI consistente e estilizada, utilizamos a biblioteca de componentes MUI. Além disso, o bundler Vite foi escolhido para uma experiência de desenvolvimento rápida e eficiente.

### 🔙 Backend
- **Framework**: NestJS
- **ORM**: TypeORM
- **Banco de Dados**: PostgreSQL
- **Linguagem**: TypeScript

O backend foi construído com NestJS e TypeScript, proporcionando um ambiente de desenvolvimento altamente tipado e orientado a objetos para facilitar o desenvolvimento e a manutenção de aplicativos server-side complexos. Utilizamos o TypeORM como ORM (Object-Relational Mapping) para simplificar a interação com o banco de dados PostgreSQL, um sistema de gerenciamento de banco de dados relacional de código aberto e altamente escalável.

### ✨ Infraestrutura
- **Banco de Dados**: PostgreSQL
- **Containers**: Docker e Docker Compose
- **Sistema Operacional recomendado**: Linux

A aplicação utiliza containers para facilitar a sua distribuição e implantação, e pode ser hospedada em ambientes Linux e Windows, sendo recomendado, o uso em Linux. A mesma, utiliza [docker-compose](https://docs.docker.com/compose/) para a inicialização do stack completo, com os serviços e recursos de infraestrutura necessários.

### 🧩 Módulos da Plataforma
A plataforma é modular, permitindo a adição e remoção de funcionalidades conforme necessário. Os principais módulos incluem:

- **🎁 Módulo de Doação**: (Em desenvolvimento) Gerenciamento de necessidades e ofertas de doações.
- **🏠 Módulo de Abrigos**: (Em desenvolvimento) Rastreamento de ocupação e necessidades dos abrigos.
- **🤝 Módulo de Voluntariado**: (Em desenvolvimento) Gerenciamento de voluntários, incluindo horários e atividades.
- **🛡️ Módulo de Segurança e Resgate**: (Em desenvolvimento) Rastreamento de operações de resgate e segurança.
- **🚚 Módulo de Logística e Distribuição**: (Em desenvolvimento) Gerenciamento de centros de distribuição e logística de suprimentos.

### 📚 Documentação e Suporte
A documentação detalhada e o suporte são cruciais para a sustentabilidade do projeto. Abaixo estão os recursos disponíveis para ajudar você a contribuir e resolver qualquer dúvida que possa ter.

**Documentação**

- [Guia de Instalação](Instalação): Instruções detalhadas sobre como configurar e executar o projeto em seu ambiente local.
- [Guia de Uso](Guia-de-Uso): Instruções sobre como utilizar a plataforma, incluindo tutoriais passo a passo.
- Documentação de APIs: Informações detalhadas sobre as APIs utilizadas no projeto, incluindo endpoints, parâmetros e exemplos de uso.
- [Guias de Contribuição](Como-contribuir): Orientações sobre como contribuir para o projeto, incluindo padrões de código, práticas recomendadas e processos de revisão.

**Suporte**

Canais de Comunicação
- Discord: [Link](https://discord.gg/8aanwVVe)
- Email: support@example.com
- [FAQs](https://github.com/orgs/Painel-Solidario-RS/discussions): Perguntas frequentes sobre o projeto, incluindo soluções para problemas comuns.
- Tutoriais: Vídeos e artigos tutoriais para ajudar você a começar a trabalhar com a plataforma e contribuir de maneira eficaz.

Se precisar de ajuda, sinta-se à vontade para usar qualquer um dos canais de suporte mencionados acima. Estamos aqui para ajudar e garantir que sua experiência com o Painel Solidário seja a melhor possível.