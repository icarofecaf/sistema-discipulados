# Sistema de Acompanhamento de Discipulados

Aplicação web desenvolvida como projeto acadêmico de extensão, com o objetivo de centralizar e organizar o acompanhamento de pessoas por meio de discipulados e visitas realizadas por responsáveis da igreja.

O sistema reúne cadastros, gerenciamento de responsáveis, colaboradores, acompanhamentos e históricos de visitas em uma única plataforma, com controle de acesso conforme o perfil do usuário.

**Acesso ao sistema:** [https://sistema-discipulados.vercel.app/](https://sistema-discipulados.vercel.app/)

**Repositório:** [https://github.com/icarofecaf/sistema-discipulados](https://github.com/icarofecaf/sistema-discipulados)

**Drive-Evidencias-chatgpt:** [https://drive.google.com/drive/folders/1URwgisJouAsz5p9ZCR6M3ROsTSQrhytz?usp=sharing).

---

## Sobre o projeto

O Sistema de Acompanhamento de Discipulados foi desenvolvido para facilitar a organização e o gerenciamento dos acompanhamentos realizados pela igreja.

A aplicação busca substituir controles manuais e informações descentralizadas por uma plataforma que permite cadastrar pessoas, distribuir responsabilidades, acompanhar discipulados e registrar visitas realizadas.

O sistema possui dois perfis de acesso:

- **Administrador:** possui acesso às funcionalidades administrativas, gerenciamento de cadastros, responsáveis, colaboradores, discipulados, transferências e indicadores gerais.
- **Responsável:** possui acesso aos próprios acompanhamentos, podendo cadastrar novas pessoas, consultar seus discipulados e registrar visitas correspondentes.

A aplicação também conta com autenticação por e-mail e senha, convites para novos usuários, validações de dados no frontend e no banco de dados e interface com tema claro e escuro.

## Funcionalidades

### Administrador

- Visualizar indicadores e resumos gerais no Dashboard.
- Consultar pessoas acompanhadas e seus respectivos cadastros.
- Cadastrar, editar, pesquisar e inativar pessoas acompanhadas.
- Identificar pessoas ativas que ainda não possuem discipulado ativo.
- Gerenciar responsáveis e seus acessos à plataforma.
- Cadastrar e gerenciar colaboradores da igreja.
- Enviar convites por e-mail para novos responsáveis e colaboradores.
- Gerenciar discipulados ativos e encerrados.
- Criar novos discipulados e selecionar seus responsáveis.
- Transferir uma pessoa para outro responsável, preservando o histórico.
- Filtrar acompanhamentos por situação.
- Consultar visitas recentes e históricos dos acompanhamentos.

### Responsável

- Acessar um Dashboard com informações dos próprios acompanhamentos.
- Cadastrar novas pessoas diretamente pelo Dashboard.
- Iniciar automaticamente um discipulado ativo ao cadastrar uma pessoa.
- Consultar seus próprios discipulados.
- Visualizar informações das pessoas sob sua responsabilidade.
- Registrar visitas dos discipulados ativos.
- Consultar o histórico das visitas realizadas.

### Acesso por convite

O administrador pode conceder acesso ao sistema a novos responsáveis ou a colaboradores cadastrados.

O processo funciona por meio de convites enviados por e-mail:

1. O administrador informa o nome e o e-mail do novo responsável ou seleciona um colaborador existente.
2. O sistema solicita o envio do convite ao Supabase Auth por meio de uma Edge Function.
3. O usuário recebe um e-mail com o link de aceitação.
4. Ao abrir o convite, é direcionado à página de definição de senha.
5. Após definir a senha, pode acessar o sistema com suas credenciais.

No caso de colaboradores, o acesso é vinculado ao cadastro existente por meio do campo `profile_id`, evitando a duplicação de registros.

### Interface e experiência do usuário

- Tema claro e tema escuro.
- Interface organizada por módulos.
- Dashboard com indicadores interativos.
- Filtros e pesquisa nas listagens.
- Modais para cadastro e edição de informações.
- Validação dos dados antes do envio dos formulários.
- Layout adaptável a diferentes tamanhos de tela.

---

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| React | Construção da interface e dos componentes |
| Vite | Ambiente de desenvolvimento e compilação |
| JavaScript | Lógica e funcionalidades da aplicação |
| HTML5 e CSS3 | Estrutura, estilização e responsividade |
| Supabase | Backend e serviços de persistência de dados |
| PostgreSQL | Banco de dados relacional |
| Supabase Auth | Autenticação e gerenciamento de usuários |
| Supabase Edge Functions | Operações administrativas executadas no backend |
| SQL / PLpgSQL | Funções, regras de negócio e validações no banco |
| Git | Controle de versão |
| GitHub | Hospedagem do código-fonte |
| Vercel | Hospedagem e publicação da aplicação |

---

## Arquitetura

O frontend foi desenvolvido utilizando React e Vite. A aplicação utiliza o Supabase como backend, disponibilizando autenticação, banco de dados PostgreSQL, políticas de segurança e funções administrativas.

Fluxo simplificado da arquitetura:

```text
                 USUÁRIO
                    |
                    v
              REACT + VITE
                FRONTEND
                    |
          +---------+---------+
          |         |         |
          v         v         v
     SUPABASE    POSTGRESQL  EDGE FUNCTIONS
        AUTH      + RLS      OPERAÇÕES
     AUTENTICAÇÃO  DADOS     ADMINISTRATIVAS
          |         |         |
          +---------+---------+
                    |
                    v
           RESPOSTA À APLICAÇÃO

       GITHUB ----------> VERCEL
       Código             Hospedagem
       Fonte              e publicação
```

O frontend realiza as operações permitidas ao usuário autenticado. As operações administrativas de gerenciamento de usuários são executadas no backend por meio de Edge Functions.

O GitHub mantém o código-fonte versionado, enquanto a Vercel realiza a compilação e a publicação da aplicação a partir da branch principal configurada.

## Banco de dados

O banco de dados utiliza PostgreSQL, disponibilizado pelo Supabase.

A estrutura principal é composta por cinco tabelas:

| Tabela | Finalidade |
|---|---|
| `profiles` | Armazena os dados complementares dos usuários e seus perfis de acesso (`admin` ou `responsavel`). |
| `pessoas_acompanhadas` | Armazena os dados das pessoas que recebem acompanhamento. |
| `colaboradores` | Mantém os cadastros administrativos dos colaboradores da igreja. |
| `discipulados` | Registra os períodos de acompanhamento, seus responsáveis, datas e status. |
| `visitas` | Armazena as visitas vinculadas a um discipulado específico. |

### Relacionamentos e histórico

- Cada registro em `profiles` corresponde a um usuário autenticado pelo Supabase Auth.
- Um responsável pode possuir vários discipulados.
- Uma pessoa acompanhada pode possuir vários registros históricos de discipulado.
- Um discipulado pode possuir várias visitas.
- Um colaborador pode ser vinculado a um perfil de acesso por meio de `colaboradores.profile_id`.

A estrutura permite preservar o histórico dos acompanhamentos. Quando ocorre uma transferência, o discipulado anterior é encerrado e um novo registro é criado para o responsável selecionado.

As visitas anteriores permanecem associadas ao discipulado original, preservando o histórico das atividades realizadas.

### Funções SQL e automações

O projeto utiliza funções no PostgreSQL para implementar regras de negócio e automatizar operações.

**`cadastrar_pessoa_acompanhada`**

Função RPC utilizada pelo responsável para cadastrar uma pessoa acompanhada. Ela verifica a autenticação e o perfil do usuário, registra a pessoa e cria automaticamente um discipulado ativo vinculado ao responsável autenticado.

**`validar_pessoa_acompanhada_trigger`**

Função acionada por um trigger antes das operações de inserção e atualização dos campos monitorados na tabela `pessoas_acompanhadas`.

A validação verifica:

- Nome: preenchimento, quantidade mínima de letras e limite de caracteres.
- Data de nascimento: validade, limite de idade e impossibilidade de datas futuras.
- Telefone: formato e quantidade de dígitos.
- Endereço: tamanho e caracteres permitidos.

Durante a atualização, a função verifica os campos que foram efetivamente modificados, evitando que dados antigos de outros campos impeçam uma alteração independente.

**Índice único de discipulado ativo**

O banco possui um índice único parcial que impede que uma mesma pessoa tenha mais de um discipulado com status `ativo` simultaneamente.

---

## Segurança e controle de acesso

O sistema utiliza recursos de segurança do Supabase para controlar o acesso aos dados e às operações administrativas.

- **Row Level Security (RLS):** aplicação de políticas de acesso no banco de dados.
- **Perfis de acesso:** separação entre `admin` e `responsavel`.
- **Função `is_admin()`:** auxilia na identificação do perfil administrativo nas políticas de segurança.
- **RPC:** a função `cadastrar_pessoa_acompanhada` verifica a sessão e o perfil do responsável antes de realizar o cadastro.
- **Triggers:** validação dos dados diretamente no PostgreSQL.
- **Edge Functions:** execução de operações administrativas protegidas no backend.
- **Autenticação:** gerenciamento de sessões e usuários pelo Supabase Auth.

A Edge Function `criar-responsavel` valida o usuário solicitante e confirma sua permissão administrativa antes de executar operações de convite e gerenciamento de acesso.

A chave `service_role` deve permanecer exclusivamente no ambiente seguro do backend, nunca sendo disponibilizada no frontend.

As validações do formulário complementam as verificações do banco de dados, proporcionando diferentes camadas de proteção contra informações inconsistentes.

---

## Executar o projeto localmente

### Pré-requisitos

- Node.js e npm.
- Git.
- Editor de código, como Visual Studio Code.
- Acesso ao projeto Supabase.

### 1. Clonar o repositório

```bash
git clone https://github.com/icarofecaf/sistema-discipulados.git
```

### 2. Acessar a pasta do projeto

```bash
cd sistema-discipulados
```

### 3. Instalar as dependências

```bash
npm install
```

No Windows PowerShell, caso a política de execução impeça o uso do comando `npm`, utilize:

```powershell
npm.cmd install
```

### 4. Configurar as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com as informações públicas de conexão com o Supabase:

```env
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=SUA_CHAVE_PUBLICAVEL
```

Substitua os valores de exemplo pelas informações do seu projeto Supabase.

**Importante:** o arquivo `.env` deve permanecer fora do repositório GitHub. Nunca inclua a chave `service_role`, senhas ou credenciais privadas nas variáveis utilizadas pelo frontend.

### 5. Iniciar o ambiente de desenvolvimento

```bash
npm run dev
```

No Windows PowerShell:

```powershell
npm.cmd run dev
```

O Vite exibirá no terminal o endereço local para abrir a aplicação no navegador, normalmente `http://localhost:5173/`. A porta pode mudar caso a padrão esteja ocupada.

Para executar localmente em uma porta específica, pode ser utilizado:

```powershell
npm.cmd run dev -- --port 5174 --strictPort
```

### 6. Gerar a compilação de produção

```bash
npm run build
```

No Windows PowerShell:

```powershell
npm.cmd run build
```

Os arquivos compilados são gerados na pasta `dist/`.

---

## Publicação

O projeto está hospedado na Vercel e integrado ao repositório GitHub.

A branch principal utilizada para as publicações é `main`. Após realizar um commit e enviar as alterações ao repositório remoto, a integração configurada na Vercel inicia uma nova implantação.

### Configurações de build

| Configuração | Valor |
|---|---|
| Framework | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |
| Production Branch | `main` |

As variáveis de ambiente necessárias ao frontend também devem estar configuradas nas configurações do projeto na Vercel.

### Comandos de versionamento

```bash
# Verificar alterações
git status

# Adicionar arquivos
git add .

# Criar commit
git commit -m "Descricao da alteracao"

# Enviar para o GitHub
git push origin main
```

---

## Observações de configuração

- A autenticação e os convites por e-mail são gerenciados pelo Supabase Auth.
- O envio de e-mails utiliza SMTP personalizado configurado no painel do Supabase.
- As credenciais SMTP devem permanecer protegidas e fora do repositório.
- Os endereços de redirecionamento dos convites precisam estar permitidos em **Authentication → URL Configuration → Redirect URLs** no Supabase.
- A Edge Function `criar-responsavel` deve estar publicada e configurada no projeto Supabase.
- A função utiliza as ações `convidar_responsavel` e `convidar_colaborador` para os respectivos fluxos de convite.
- A tela `DefinirSenha` é utilizada para que o usuário convidado configure sua própria senha.
- O arquivo `.env` não deve ser enviado ao GitHub.

## Regras de negócio importantes

1. O sistema possui dois perfis de acesso: `admin` e `responsavel`.
2. Somente administradores podem realizar operações administrativas e transferir discipulados.
3. Responsáveis podem cadastrar pessoas acompanhadas por meio do Dashboard.
4. Ao cadastrar uma pessoa pelo fluxo do responsável, o sistema cria automaticamente um discipulado ativo vinculado ao usuário autenticado.
5. Responsáveis podem consultar seus próprios acompanhamentos e registrar visitas correspondentes aos discipulados ativos.
6. Uma pessoa não pode possuir dois discipulados ativos simultaneamente.
7. A transferência encerra o discipulado anterior e cria um novo para o responsável selecionado.
8. As visitas anteriores permanecem associadas ao discipulado em que foram registradas.
9. Encerrar um discipulado não exclui o cadastro da pessoa acompanhada.
10. O vínculo `colaboradores.profile_id` conecta o cadastro do colaborador à respectiva conta autenticada.
11. As validações dos dados são executadas na interface e também no banco de dados.

---

## Testes realizados

Durante o desenvolvimento, foram realizados testes funcionais para verificar as principais funcionalidades da aplicação.

### Autenticação e permissões

- Login com perfil de administrador.
- Login com perfil de responsável.
- Restrição de funcionalidades conforme o perfil.
- Envio e recebimento de convites por e-mail.
- Definição de senha por meio do link de convite.
- Vínculo entre colaborador e perfil autenticado.

### Cadastros e acompanhamentos

- Cadastro, consulta, edição e alteração de status de pessoas acompanhadas.
- Cadastro de pessoas pelo administrador.
- Cadastro de pessoas pelo responsável diretamente no Dashboard.
- Criação automática de discipulado ativo por meio da RPC.
- Consulta dos acompanhamentos em Meus discipulados.
- Criação, encerramento e transferência de discipulados.
- Preservação do histórico após transferências.

### Validação e integridade

- Bloqueio de nomes com caracteres e formatos inválidos.
- Validação de datas de nascimento.
- Validação de telefones.
- Validação de endereços.
- Bloqueio de dados inválidos diretamente no PostgreSQL.
- Testes de atualização e inserção com dados válidos.
- Verificação do funcionamento das regras de validação por trigger.

### Visitas

- Registro de visitas por responsável.
- Consulta do histórico de visitas.
- Associação das visitas ao discipulado correspondente.
- Atualização dos indicadores após novos registros.

### Interface e publicação

- Alternância entre tema claro e escuro.
- Filtros e pesquisa nos módulos.
- Navegação conforme o perfil do usuário.
- Compilação de produção com Vite.
- Publicação do código no GitHub.
- Implantação da aplicação pela Vercel.

**Observação sobre e-mails:** o fluxo de convites foi testado com SMTP personalizado utilizando Gmail. Durante os testes, a primeira mensagem foi direcionada à pasta Spam. A entregabilidade deve ser acompanhada em uso contínuo.

---

## Documentação técnica

O projeto possui uma documentação técnica complementar, que apresenta informações detalhadas sobre arquitetura, banco de dados, relacionamentos, funções SQL, segurança, autenticação, módulos, regras de negócio, testes e configuração do ambiente.

**Versão atual:** 3.0 — 25 de novembro de 2026.

---

## Projeto

**Projeto acadêmico de extensão — Sistema de Acompanhamento de Discipulados**

**Repositório:** [icarofecaf/sistema-discipulados](https://github.com/icarofecaf/sistema-discipulados)

**Aplicação publicada:** [sistema-discipulados.vercel.app](https://sistema-discipulados.vercel.app/)

**Backend e banco de dados:** Supabase / PostgreSQL.

**Hospedagem:** Vercel.

**Drive-Evidencias-chatgpt:** [https://drive.google.com/drive/folders/1URwgisJouAsz5p9ZCR6M3ROsTSQrhytz?usp=sharing).
