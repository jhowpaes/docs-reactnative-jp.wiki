Essas estruturas que utilizo em meus projetos pessoais e de alguns clientes da minha empresa.

## Estrutura modular básica para projetos pequenos.

```sh 

/my-app
├── __tests__
│   ├── components
│   ├── screens
│   ├── redux
│   │   ├── feature1
│   │   ├── feature2
│   │   └── ...
│   └── services
├── src
│   ├── assets
│   │   ├── images
│   │   └── fonts
│   ├── components
│   ├── constants
│   ├── navigation
│   ├── features
│   │   ├── feature1
│   │   │   ├── components
│   │   │   ├── screens
│   │   │   ├── redux
│   │   │   │   ├── actions
│   │   │   │   ├── reducers
│   │   │   │   └── types
│   │   │   └── services
│   │   └── feature2
│   │       └── ...
│   ├── redux
│   │   ├── actions
│   │   ├── reducers
│   │   ├── store
│   │   └── types
│   ├── services
│   ├── utils
│   └── App.tsx
├── .env
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md


```

### Explicação da estrutura:

- **__tests__:** Contém todos os testes do seu aplicativo. Os testes podem ser organizados em subpastas que correspondem à estrutura do código-fonte ou até mesmo dentro das pastas de cada feature.
- **src:** Esta é a pasta onde fica a maior parte do código do aplicativo.
- **assets:** Contém todos os recursos estáticos, como imagens e fontes.
- **components:** Contém todos os componentes React compartilhados e reutilizáveis.
- **constants:** Contém todas as constantes do aplicativo, como cores, tamanhos de texto, URLs de API, etc.
- **navigation:** Contém toda a lógica de navegação do aplicativo.
- **features:** Contém todos os módulos do aplicativo, basicamente os módulos são funcionalidade do aplicativo
- **feature1:** Seria a funcionalidade e dentro tem sua estrutura que segue basicamente a mesma estrutura da base do projeto.
- **redux:** Contém tudo relacionado ao Redux, incluindo ações, redutores, a loja Redux e tipos de ação.
- **screens:** Contém todos os componentes de tela do aplicativo.
- **services:** Contém todos os serviços do aplicativo, como serviços de API.
- **utils:** Contém todas as funções auxiliares e utilitários que são usados em todo o aplicativo.
**.env:** Contém todas as variáveis de ambiente do aplicativo.
**.gitignore:** Lista todos os arquivos e pastas que o Git deve ignorar.
**package.json:** Contém todas as dependências do aplicativo e scripts.
**tsconfig.json:** Contém as configurações do TypeScript para o projeto.
**README.md:** Fornece uma visão geral do projeto e instruções para desenvolvimento e implantação.

🚨 Essa estrutura permite a escalabilidade e a modularização do aplicativo, pois cada parte do aplicativo tem seu próprio lugar e pode ser desenvolvida, testada e escalonada de forma independente. Os padrões de projeto podem ser aplicados em todos os níveis do aplicativo, desde a organização geral do código até a implementação específica de componentes e funções.


## estrutura modular com MVVM

```sh

/my-app
├── __tests__
│   ├── components
│   ├── screens
│   ├── redux
│   │   ├── feature1
│   │   ├── feature2
│   │   └── ...
│   └── services
├── src
│   ├── assets
│   │   ├── images
│   │   └── fonts
│   ├── components
│   ├── constants
│   ├── navigation
│   ├── features
│   │   ├── feature1
│   │   │   ├── models
│   │   │   ├── viewModels
│   │   │   ├── views
│   │   │   ├── redux
│   │   │   │   ├── actions
│   │   │   │   ├── reducers
│   │   │   │   └── types
│   │   │   └── services
│   │   └── feature2
│   │       └── ...
│   ├── redux
│   │   ├── actions
│   │   ├── reducers
│   │   ├── store
│   │   └── types
│   ├── services
│   ├── utils
│   └── App.tsx
├── .env
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md

```

### Explicação da estrutura:

- **models:** Este diretório armazena as definições de dados (ou seja, os modelos) que representam os objetos com os quais o aplicativo trabalha.
- **viewModels:** Aqui fica as ViewModel, que são responsáveis por expor os dados necessários para as visualizações e para lidar com a lógica de negócios. Eles não devem saber nada sobre a interface do usuário.
- **views:** Aqui fica as Views (tanto componentes quanto telas), que são responsáveis apenas pela interface do usuário. Eles se comunicam com os ViewModel para receber os dados que precisam e para informar sobre ações do usuário.
- **redux:** Aqui estão os arquivos relacionados ao Redux para gerenciamento de estado.
- **services:** Este diretório contém todos os serviços (por exemplo, chamadas de API) que são usados pelos ViewModel.

🚨 A regra geral é que as Views se comunicam com os ViewModel, que por sua vez lidam com os Models e Services. Os ViewModel expõem dados para as Views, mas não têm conhecimento direto da interface do usuário. Este é um padrão comum usado para separar a lógica de negócios da lógica de apresentação, tornando o código mais gerenciável e escalável.

## Estrutura com MVC

```sh

/my-app
├── __tests__
│   ├── components
│   ├── screens
│   ├── redux
│   │   ├── feature1
│   │   ├── feature2
│   │   └── ...
│   └── services
├── src
│   ├── assets
│   │   ├── images
│   │   └── fonts
│   ├── components
│   ├── constants
│   ├── navigation
│   ├── features
│   │   ├── feature1
│   │   │   ├── models
│   │   │   ├── views
│   │   │   ├── controllers
│   │   │   ├── redux
│   │   │   │   ├── actions
│   │   │   │   ├── reducers
│   │   │   │   └── types
│   │   │   └── services
│   │   └── feature2
│   │       └── ...
│   ├── redux
│   │   ├── actions
│   │   ├── reducers
│   │   ├── store
│   │   └── types
│   ├── services
│   ├── utils
│   └── App.tsx
├── .env
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md

```

## Explicação da estrutura:

- **models:** Este diretório contém as definições de dados (ou seja, os modelos) que representam os objetos com os quais o aplicativo trabalha.
- **views:** Este diretório abriga as Views (tanto componentes quanto telas), que são responsáveis apenas pela interface do usuário. Eles se comunicam com os Controllers para receber os dados que precisam e para informar sobre ações do usuário.
- **controllers:** Aqui estão os Controllers, que são responsáveis por controlar a interação entre as Views e os Models. Eles lidam com a lógica de negócios e atualizam as Views conforme necessário.
- **redux:** Aqui estão os arquivos relacionados ao Redux para gerenciamento de estado.
- **services:** Este diretório contém todos os serviços (por exemplo, chamadas de API) que são usados pelos Controllers.

🚨 A regra geral é que as Views se comunicam com os Controllers, que por sua vez lidam com os Models e Services. Os Controllers gerenciam e coordenam a lógica de negócios, atualizando as Views conforme necessário. Este é um padrão comum usado para separar a lógica de negócios da lógica de apresentação, tornando o código mais gerenciável e escalável.

## Estrutura para monorepo

...