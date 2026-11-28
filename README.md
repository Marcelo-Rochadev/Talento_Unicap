# 🎓 Talentos UNICAP

> Plataforma web de empregabilidade acadêmica que conecta estudantes da **Universidade Católica de Pernambuco (UNICAP)** a empresas, em um único ambiente digital.

![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

O **Talentos UNICAP** é um projeto acadêmico desenvolvido pela iniciativa **Combogó**, no âmbito da UNICAP. Ele também serve de base para a Especificação de Requisitos de Software (ERS) da disciplina de **Engenharia de Software**, sob orientação do professor **Rafael Roque**.

---

## 📌 Sobre o projeto

Estudantes universitários costumam ter dificuldade para reunir experiências acadêmicas, projetos e certificações em um currículo padronizado e acessível ao mercado. Já as empresas que recrutam estagiários e profissionais em início de carreira enfrentam canais dispersos e têm dificuldade para encontrar perfis compatíveis por curso, período, habilidades e disponibilidade.

O Talentos UNICAP funciona como uma **ponte digital** entre a formação acadêmica e o mercado de trabalho:

- **Alunos** criam, gerenciam, importam e exportam seus currículos, acompanham vagas e recebem mensagens de empresas.
- **Empresas** estruturam seu perfil institucional, publicam vagas, buscam talentos compatíveis e entram em contato direto com os estudantes.
- **Visitantes** acessam a página inicial e os currículos públicos que os alunos autorizaram.

---

## ✨ Funcionalidades

| Módulo | O que faz |
|---|---|
| **Autenticação e Contas** | Cadastro e login de alunos (e-mail) e empresas (e-mail ou CNPJ), confirmação de e-mail, recuperação/redefinição de senha e controle de sessão. |
| **Currículo do Aluno** | Perfil profissional, formação, experiências, habilidades, projetos, certificações, upload de comprovantes e controle de disponibilidade/visibilidade. |
| **Importação do LinkedIn** | Leitura local do ZIP oficial do LinkedIn, conversão dos CSVs, sanitização, deduplicação e revisão seletiva antes de gravar. |
| **Visualização e Exportação** | Pré-visualização do currículo, página pública compartilhável, exportação em **PDF** e **DOCX** no navegador e peça visual para redes sociais. |
| **Perfil e Busca de Talentos** | Perfil empresarial com foto, busca filtrada de alunos, identificação de candidatos compatíveis e análise de currículos. |
| **Gestão de Vagas** | Publicação exclusiva por empresas, vínculo de requisitos e habilidades, listagem, edição, encerramento e consulta pelos alunos. |
| **Mensagens** | Envio de mensagens de empresas para estudantes, caixa de saída empresarial e caixa de entrada no painel do aluno. |

Além disso, o cadastro de endereço usa a **API de Localidades do IBGE** para sugerir cidades e estados.

---

## 🧱 Arquitetura e tecnologias

O front-end é **estático** (HTML5, CSS3 e JavaScript modular, sem etapa de build), publicado na **Vercel**, e consome diretamente os serviços do **Supabase** como backend (BaaS). Essa arquitetura substituiu a implementação anterior em API REST com Spring Boot.

```
Usuário → Front-end estático (Vercel) → Supabase
                                         ├─ Auth
                                         ├─ PostgreSQL + Row Level Security (RLS)
                                         ├─ Storage (fotos e comprovantes)
                                         └─ Edge Functions (login por CNPJ)
```

| Camada | Tecnologia |
|---|---|
| Front-end | HTML5, CSS3 e JavaScript |
| Autenticação / Banco / Acesso | Supabase Auth, PostgreSQL e RLS |
| Armazenamento / Serverless | Supabase Storage e Edge Functions (`login-empresa-cnpj`) |
| Exportação de currículo | PDF (jsPDF + html2canvas) e DOCX (docx + FileSaver) |
| Importação LinkedIn / API externa | JSZip (leitura local com SRI) e API de Localidades do IBGE |
| Deploy | Vercel (`vercel.json`) |

### Organização do código JavaScript

O código é separado por responsabilidade:

```
js/
├── config/     # config.js, supabaseclient.js
├── security/   # auth.js, http.js
├── services/   # aluno-service.js, empresa-service.js, mensagem-service.js,
│               # export-service.js, linkedin-import-service.js
├── pages/      # scripts de cada página
└── utils/      # mascaras.js, cursos.js, cidades.js, mobile-nav.js
```

---

## 🖥️ Páginas da aplicação

A interface é composta por **17 páginas HTML**, estilizadas por `css/style.css`, com layout responsivo e navegação mobile.

| Grupo | Páginas |
|---|---|
| **Público e autenticação** | `index.html`, `login.html`, `register.html`, `cadastro-empresa.html`, `confirmacao-email.html`, `recuperar-senha.html`, `redefinir-senha.html` |
| **Ambiente do aluno** | `dashboard.html`, `preview.html`, `public.html`, `exportacao-instagram.html`, `caixa-entrada-aluno.html` |
| **Ambiente da empresa** | `busca-talentos.html`, `curriculo-empresa.html`, `cadastro-vaga.html`, `lista-vagas.html`, `caixa-saida-empresa.html` |

---

## 🗄️ Banco de dados

O PostgreSQL do Supabase possui **12 entidades principais**:

`usuarios`, `perfis_aluno`, `perfis_empresa`, `experiencias`, `habilidades`, `formacoes`, `projetos`, `certificacoes`, `comprovantes`, `vagas`, `vaga_habilidades` e `mensagens`.

As evoluções do banco são versionadas em `supabase/migrations/`:

- `001_experiencias_habilidades.sql`
- `002_perfis_aluno_curso_periodo_endereco.sql`
- `003_vagas_somente_empresas_criam.sql`

---

## 🔐 Segurança e privacidade

- **Row Level Security (RLS)**: cada usuário lê e altera apenas os registros permitidos para a sua conta. Alunos não conseguem criar vagas.
- **Chaves protegidas**: o front-end usa somente a chave pública do Supabase. A `service_role` e demais segredos ficam nos *Secrets* do Supabase, acessíveis apenas pelas Edge Functions.
- **Login por CNPJ seguro**: a Edge Function `login-empresa-cnpj` valida as credenciais no servidor e retorna a sessão sem expor o e-mail interno ao navegador.
- **Importação do LinkedIn 100% local**: o ZIP é processado no navegador, sem envio a servidores externos, com limpeza de HTML, respeito aos tamanhos máximos, aceitação apenas de URLs `http(s)` e **SRI** no carregamento do JSZip via CDN.
- **LGPD**: o aluno controla explicitamente a visibilidade pública do seu currículo, e os dados são protegidos por políticas RLS.

---

## 🔗 Importação do LinkedIn

Como o LinkedIn não tem API pública e proíbe *scraping*, a importação usa apenas o **ZIP oficial exportado pelo próprio aluno**.

Para obter o arquivo, acesse [linkedin.com/mypreferences/d/download-my-data](https://www.linkedin.com/mypreferences/d/download-my-data) e envie o ZIP pelo modal de importação no `dashboard.html`. Antes de gravar, o aluno revisa os itens encontrados e salva somente o que mantiver selecionado.

| Arquivo do LinkedIn | Destino no Talentos UNICAP |
|---|---|
| `Profile.csv` | Sobre mim, endereço, cidade/estado, GitHub e portfólio |
| `PhoneNumbers.csv` | Telefone (prioriza celular brasileiro) |
| `Positions.csv` | Experiências profissionais (sem data de término = trabalho atual) |
| `Education.csv` | Formação acadêmica, curso e período estimado pela data de início |
| `Skills.csv` / `Languages.csv` | Habilidades (Técnica, Soft Skill ou Ferramenta) e idiomas com nível |
| `Projects.csv` | Projetos (com data de término = status Concluído) |
| `Certifications.csv` | Certificações (**sem data de emissão não são importadas**) |

---

## 🚀 Como executar localmente

### Pré-requisitos

- Navegador atual (Chrome, Firefox, Edge ou Safari)
- [Node.js](https://nodejs.org/) (para usar o `npx serve`) ou a extensão **Live Server** do VS Code
- Um projeto no [Supabase](https://supabase.com/)

### Passo a passo

1. **Clone o repositório**

   ```bash
   git clone https://github.com/CombogoOrganizacao/Talentos_Unicap.git
   cd Talentos_Unicap
   ```

2. **Configure o Supabase** com a URL e a chave pública (*anon*) do seu projeto nos arquivos `js/config/config.js` e `js/config/supabaseclient.js`.

   > ⚠️ Nunca coloque a chave `service_role` no código do cliente.

3. **Prepare o projeto no Supabase**: Auth, RLS, Storage, migrations (`supabase/migrations/`) e a Edge Function `login-empresa-cnpj`.

4. **Inicie um servidor HTTP local**

   ```bash
   npx serve .
   ```

   Ou use o **Live Server** do VS Code.

   > ⚠️ Não abra os arquivos diretamente pelo protocolo `file://`, pois o navegador bloqueia módulos e requisições.

---

## ☁️ Deploy na Vercel

O front-end é implantado de forma estática por meio do arquivo `vercel.json`. Após publicar, configure em **Authentication > URL Configuration** no Supabase as URLs de redirecionamento:

```
https://SEU-DOMINIO/confirmacao-email.html
https://SEU-DOMINIO/redefinir-senha.html
```

As URLs de retorno usam `window.location.origin`, então o mesmo código funciona em ambiente local, na Vercel ou em domínio próprio.

---

## 📋 Requisitos do sistema (resumo da ERS)

A especificação completa (versão 1.1, de 27/11/2026) segue o modelo RUP, com apoio de boas práticas da IEEE Std 830 e da ISO/IEC/IEEE 29148.

<details>
<summary><b>Requisitos funcionais (RF01 a RF11)</b></summary>

| ID | Requisito | Prioridade |
|---|---|---|
| RF01 | Cadastrar e autenticar alunos por e-mail | Essencial |
| RF02 | Confirmar e-mail e reenviar confirmação de cadastro | Essencial |
| RF03 | Recuperar e redefinir senha | Essencial |
| RF04 | Cadastrar contas empresariais | Essencial |
| RF05 | Autenticar empresas por e-mail ou CNPJ | Essencial |
| RF06 | Gerenciar sessão, identificação de perfil e logout | Essencial |
| RF07 | Criar e editar perfil profissional do aluno | Essencial |
| RF08 | Gerenciar certificações e fazer upload de comprovantes | Importante |
| RF09 | Controlar disponibilidade para estágio e visibilidade do perfil | Essencial |
| RF10 | Visualizar currículo formatado e perfil público | Essencial |
| RF11 | Exportar currículo em PDF, DOCX e formato visual | Importante |

</details>

<details>
<summary><b>Requisitos não funcionais (RNF01 a RNF11)</b></summary>

| ID | Requisito | Tipo | Prioridade |
|---|---|---|---|
| RNF01 | Navegação clara e responsiva | Usabilidade | Importante |
| RNF02 | Revisão transparente na importação do LinkedIn | Usabilidade | Importante |
| RNF03 | Controle de acesso em nível de linha (RLS) | Segurança / Confiabilidade | Essencial |
| RNF04 | Proteção de credenciais administrativas e sigilo no login por CNPJ | Segurança | Essencial |
| RNF05 | Privacidade, sanitização e integridade na importação | Segurança / Confiabilidade | Essencial |
| RNF06 | Proteção no Storage e versionamento do banco | Confiabilidade | Essencial |
| RNF07 | Carregamento inicial das páginas em até 3 s | Desempenho | Importante |
| RNF08 | Autenticação, salvamento, busca e listagem em até 3 s | Desempenho | Essencial |
| RNF09 | Exportação de PDF/DOCX em até 5 s | Desempenho | Importante |
| RNF10 | Organização modular e manutenção do código | Manutenibilidade | Essencial |
| RNF11 | Portabilidade entre ambientes e navegadores | Portabilidade | Importante |

</details>

<details>
<summary><b>Restrições de design (RD01 a RD04)</b></summary>

| ID | Restrição | Prioridade |
|---|---|---|
| RD01 | Front-end estático, sem etapa de build | Essencial |
| RD02 | Backend centralizado em Supabase | Essencial |
| RD03 | Execução local via servidor HTTP | Essencial |
| RD04 | Importação do LinkedIn via pacote oficial | Essencial |

</details>

---

## 👥 Equipe

**Desenvolvedores do projeto**

- Marcelo Rocha
- Kauã Lucas

**Equipe de Engenharia de Software (ERS)**

- Jonas José
- Marcelo Rocha
- Kauã Lucas
- Kalleu Damasceno
- Maria Eduarda Gleyce

**Orientação:** Prof. Rafael Roque, disciplina de Engenharia de Software, UNICAP.

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT**. As bibliotecas open-source (jsPDF, html2canvas, docx, FileSaver e JSZip) e os serviços externos (Supabase, Vercel e API do IBGE) seguem os termos e licenças de cada provedor.

---

<p align="center">
  Desenvolvido pela iniciativa <b>Combogó</b> · Universidade Católica de Pernambuco (UNICAP) · 2026
</p>
