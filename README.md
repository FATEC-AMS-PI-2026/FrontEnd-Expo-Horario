# Sistema de Gestão e Organização Acadêmica Mobile

![Expo](https://img.shields.io/badge/Expo-1B1F23?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)

## 📌 Sobre o projeto

Aplicativo desenvolvido para facilitar a consulta e a organização das informações acadêmicas da Fatec Dom Amaury Castanho — Itu.

O aplicativo permite que alunos e professores consultem horários acadêmicos, professores, salas e laboratórios, utilizando os dados oficiais provenientes do [GINI — Backend](https://github.com/PI-AMS-2025-2026/backend-java).

Este repositório concentra o código-fonte e as informações técnicas do frontend Mobile.

## 📚 Documentação oficial

A documentação completa do aplicativo está centralizada no repositório `docs-gini`, na pasta `docs-FrontEnd-Expo`.

A documentação contempla:

- Visão geral;
- Regras de negócio;
- Requisitos;
- Protótipos;
- Arquitetura;
- Integração com a API;
- Planejamento.

**[Acessar a documentação do Frontend Mobile](https://github.com/FATEC-AMS-PI-2026/docs-gini/tree/main/docs-FrontEnd-Expo)**

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Expo | Desenvolvimento e execução do aplicativo. |
| React Native | Desenvolvimento das interfaces. |
| React | Construção e gerenciamento dos componentes. |
| TypeScript | Tipagem do código-fonte. |
| Expo Router | Gerenciamento das rotas e navegação. |
| NativeWind | Estilização das interfaces. |
| Tailwind CSS | Definição e aplicação dos estilos. |
| AsyncStorage | Armazenamento local. |
| React Context API | Gerenciamento de temas. |
| Lucide | Biblioteca de ícones. |
| Vitest | Configuração de testes automatizados. |
| Playwright | Suporte aos testes em navegador. |
| ESLint | Análise estática do código. |

## 📋 Pré-requisitos

Antes de executar o projeto, verifique se possui:

| Ferramenta | Descrição |
|---|---|
| Node.js (LTS) | [Download](https://nodejs.org/) |
| npm | Gerenciador de dependências instalado com o Node.js. |
| Git | [Download](https://git-scm.com/) |
| Visual Studio Code | [Download](https://code.visualstudio.com/) — recomendado. |
| Expo Go | Necessário para execução por meio do Expo Go em dispositivo físico compatível. |
| Backend | API acadêmica disponível e acessível ao aplicativo. |
| Android Studio | Opcional, para execução em emuladores Android. |
| Xcode | Opcional, para execução em simuladores iOS no macOS. |

O projeto utiliza uma versão LTS do Node.js compatível com o SDK do Expo instalado. Atualmente, não há uma versão específica do Node.js definida no `package.json`.

Para verificar as ferramentas instaladas, execute:

```bash
node -v
npm -v
git --version
```

## 🚀 Instalação e execução

### 1. Clonar o repositório

```bash
git clone https://github.com/FATEC-AMS-PI-2026/FrontEnd-Expo-Horario.git
```

### 2. Acessar o diretório

```bash
cd FrontEnd-Expo-Horario
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Configurar a URL da API

A configuração da URL base da API está localizada no arquivo:

`src/services/api.ts`

Para execução local no navegador, considerando que o backend esteja sendo executado na mesma máquina:

```typescript
export const API_URL = "http://localhost:8080";
```

Para execução em um dispositivo físico, substitua o endereço pelo IP da máquina responsável pela execução do backend.

Exemplo:

```typescript
export const API_URL = "http://192.168.0.100:8080";
```

O endereço apresentado é ilustrativo e deverá ser substituído pelo IP correspondente ao ambiente de desenvolvimento.

Certifique-se de que o dispositivo possui acesso à rede e à porta utilizada pela API.

#### Variáveis de ambiente

Atualmente, a URL base da API é configurada diretamente no arquivo `src/services/api.ts`, sem a utilização de variáveis de ambiente para essa finalidade.

### 5. Iniciar o aplicativo

```bash
npx expo start
```

Após iniciar o servidor de desenvolvimento:

- Pressione `w` para executar no navegador;
- Escaneie o QR Code para executar em um dispositivo físico com Expo Go compatível;
- Pressione `a` para executar em um emulador Android configurado;
- Pressione `i` para executar no simulador iOS, disponível no macOS com Xcode.

### Comandos de execução

| Comando | Finalidade |
|---|---|
| `npm start` | Iniciar o servidor de desenvolvimento Expo. |
| `npm run android` | Iniciar a execução no Android. |
| `npm run ios` | Iniciar a execução no iOS. |
| `npm run web` | Iniciar a execução no navegador. |
| `npx expo start --clear` | Iniciar o Expo limpando o cache. |

## 📂 Estrutura do projeto

```text
FrontEnd-Expo-Horario/
├── .storybook/
├── assets/
├── docs/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (tabs)/
│   │   ├── classdetails/
│   │   ├── settings/
│   │   ├── _layout.tsx
│   │   └── index.tsx
│   ├── components/
│   │   └── modals/
│   ├── services/
│   └── theme/
├── app.json
├── package.json
├── package-lock.json
├── tsconfig.json
├── metro.config.js
├── eslint.config.js
├── vitest.config.ts
└── README.md
```

A estrutura apresentada destaca os principais diretórios e arquivos do projeto.

| Diretório | Responsabilidade |
|---|---|
| `.storybook/` | Configurações relacionadas ao Storybook. |
| `assets/` | Imagens, fontes, ícones e demais recursos visuais. |
| `docs/` | Documentação técnica existente no repositório. |
| `src/app/` | Telas, rotas e layouts de navegação. |
| `src/components/` | Componentes reutilizáveis da interface. |
| `src/services/` | Integração com a API, validações e processamento de dados. |
| `src/theme/` | Gerenciamento de temas e configurações visuais. |

## ⚙️ Configurações do projeto

| Arquivo | Finalidade |
|---|---|
| `app.json` | Configurações gerais do Expo e das plataformas Android, iOS e Web. |
| `package.json` | Dependências e comandos do projeto. |
| `package-lock.json` | Registro das versões das dependências instaladas. |
| `tsconfig.json` | Configuração do TypeScript. |
| `metro.config.js` | Configuração do empacotador Metro. |
| `eslint.config.js` | Configuração da análise estática do código. |
| `vitest.config.ts` | Configuração dos testes automatizados. |
| `src/services/api.ts` | Configuração da URL base da API. |

## 🧭 Navegação

O aplicativo utiliza Expo Router para o gerenciamento das rotas, utilizando a estrutura de arquivos e diretórios presente em `src/app/`.

| Diretório | Responsabilidade |
|---|---|
| `(auth)/` | Interfaces de acesso, seleção de perfil e identificação acadêmica. |
| `(tabs)/` | Principais telas de consulta acadêmica e configurações. |
| `classdetails/` | Detalhes de salas e laboratórios. |
| `settings/` | Telas complementares de configurações. |

Os layouts de navegação são definidos nos arquivos `_layout.tsx`.

Os fluxos e as representações das telas estão disponíveis na [documentação oficial do Mobile](https://github.com/FATEC-AMS-PI-2026/docs-gini/tree/main/docs-FrontEnd-Expo).

## 🌐 Integração com a API

A comunicação com a API ocorre por meio de requisições HTTP, utilizando a função `fetch`, com recebimento de informações em formato JSON.

Os dados acadêmicos consumidos incluem:

- Cursos e turmas;
- Disciplinas;
- Horários acadêmicos;
- Professores;
- Salas e laboratórios;
- Recursos dos ambientes;
- Alocações acadêmicas.

As requisições são realizadas pelos serviços localizados em `src/services/` e por determinadas telas do aplicativo.

O detalhamento dos endpoints, parâmetros, paginação e tratamento de erros está disponível na [documentação de API do Mobile](https://github.com/FATEC-AMS-PI-2026/docs-gini/tree/main/docs-FrontEnd-Expo/06%20-%20API).

O aplicativo não modifica os registros acadêmicos oficiais mantidos pelo GINI.

## 💾 Armazenamento local

O aplicativo utiliza a biblioteca AsyncStorage para persistir informações no dispositivo.

Entre os dados armazenados estão:

- Perfil selecionado pelo usuário;
- Curso e turma selecionados;
- Personalizações da grade horária;
- Informações relacionadas à transição acadêmica.

O armazenamento local é utilizado por serviços e telas do aplicativo, permitindo recuperar determinadas informações entre diferentes sessões de utilização.

O AsyncStorage não substitui o banco de dados oficial e não constitui um mecanismo seguro de autenticação.

## 🔄 Sincronização e funcionamento offline

Os dados acadêmicos oficiais são consultados por meio da API.

As personalizações da grade horária são armazenadas localmente e relacionadas aos dados recuperados durante o carregamento das informações acadêmicas.

Essas alterações não modificam os registros oficiais do GINI.

Atualmente, não existe uma estratégia completa de sincronização entre dispositivos ou de funcionamento offline para todas as funcionalidades.

A consulta de informações acadêmicas atualizadas depende da disponibilidade da API e da conexão com a rede.

## 🔐 Autenticação e permissões

O aplicativo possui dois perfis previstos:

- Aluno;
- Professor.

As informações e funcionalidades apresentadas consideram o perfil selecionado pelo usuário.

Atualmente, o frontend utiliza validações locais e armazenamento do perfil no dispositivo.

Os mecanismos definitivos de cadastro, autenticação, recuperação de senha e validação das permissões pelo servidor permanecem pendentes de definição pela equipe, com revisão prevista para 2027.

As restrições aplicadas nas interfaces não substituem os mecanismos seguros de autenticação e autorização pelo servidor.

### Permissões do dispositivo

As configurações relacionadas às plataformas Android e iOS estão localizadas no arquivo `app.json`.

Na configuração atual, não foram identificadas declarações explícitas de permissões especiais para acesso à câmera, localização ou microfone.

## 🎨 Gerenciamento de temas

O aplicativo possui suporte aos temas claro e escuro, utilizando a Context API do React.

O gerenciamento dos temas está localizado no arquivo:

`src/theme/ThemeContext.tsx`

As configurações visuais são compartilhadas entre as telas e os componentes reutilizáveis.

## 🧪 Testes e qualidade de código

### ESLint

Para executar a análise estática do código:

```bash
npm run lint
```

### TypeScript

Para verificar a existência de erros de tipagem:

```bash
npx tsc --noEmit
```

### Vitest

O projeto possui configurações de testes utilizando Vitest, Playwright e integração com Storybook.

As configurações estão localizadas no arquivo:

`vitest.config.ts`

Atualmente, não existe um script específico de testes definido no `package.json`.

A execução dos testes automatizados depende da revisão das dependências e configurações existentes.

Após a regularização do ambiente de testes, poderá ser utilizado o comando:

```bash
npx vitest run
```

## 📦 Geração de builds

### Web

Para gerar uma exportação estática da versão Web:

```bash
npx expo export --platform web
```

Os arquivos gerados são disponibilizados, por padrão, no diretório `dist/`.

### Android e iOS

A geração de builds nativos poderá ser realizada utilizando o Expo Application Services (EAS Build).

A configuração definitiva dos processos de build, assinatura e distribuição ainda deverá ser estabelecida pela equipe.

Para mais informações, consulte a [documentação oficial do EAS Build](https://docs.expo.dev/build/introduction/).

## ⚠️ Situação atual

O aplicativo encontra-se em desenvolvimento.

Entre as definições e melhorias pendentes estão:

- Definição dos fluxos definitivos de cadastro, autenticação e recuperação de senha, prevista para 2027;
- Validação segura das permissões pelo servidor;
- Integração definitiva da transição acadêmica com os dados oficiais;
- Revisão das configurações de testes automatizados;
- Configuração da geração e distribuição de builds nativos.

As limitações e demais informações sobre a implementação estão registradas na documentação oficial.

## 🔗 Links importantes

| Recurso | Link |
|---|---|
| Documentação Mobile | [docs-FrontEnd-Expo](https://github.com/FATEC-AMS-PI-2026/docs-gini/tree/main/docs-FrontEnd-Expo) |
| Documentação geral | [docs-gini](https://github.com/FATEC-AMS-PI-2026/docs-gini) |
| Quadro de atividades | [GitHub Projects](https://github.com/orgs/FATEC-AMS-PI-2026/projects/6) |
| Protótipo | [Figma](https://www.figma.com/design/QczdQzOlfUyhrT4cHl0oUm/APP-Hor%C3%A1rios---Fatec) |
| Sistema de origem dos dados | [GINI — Backend](https://github.com/PI-AMS-2025-2026/backend-java) |
| Documentação do Expo | [Expo Docs](https://docs.expo.dev/) |
| Documentação do React Native | [React Native](https://reactnative.dev/) |
| Orientações do Projeto Integrador | [Organização Oficial dos Repositórios](https://glaucotodesco.notion.site/Organiza-o-Oficial-dos-Reposit-rios-3b25d52a81f580e59540c3562cdb9af7) |

---

<p align="center">
  <strong>Fatec Dom Amaury Castanho — Itu</strong>
  <br>
  Análise e Desenvolvimento de Sistemas — AMS
  <br>
  Projeto Integrador — 2026
</p>
