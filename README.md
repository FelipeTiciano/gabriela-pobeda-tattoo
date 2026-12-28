# Gabriela Pobeda Tattoo

MVP de aplicação web responsiva para organização de clientes e agendamentos de um estúdio de tatuagem, desenvolvido na disciplina Projeto de Software.

## Objetivo

Facilitar o controle da agenda do estúdio, centralizando informações dos clientes, sessões, valores e sinais em uma interface simples.

## Funcionalidades

- Cadastro de agendamentos.
- Registro do nome do cliente, data, horário e tatuagem planejada.
- Controle do valor da sessão e do sinal pago.
- Campo para observações.
- Cancelamento e reativação de agendamentos.
- Validação de campos obrigatórios e horários duplicados.
- Persistência dos agendamentos no armazenamento local do navegador.

## Privacidade e armazenamento

- Os agendamentos são armazenados no `localStorage` do navegador, no perfil local utilizado para abrir a aplicação.
- Esses dados não são criptografados pela aplicação. Pessoas com acesso ao mesmo perfil do navegador ou scripts executados na mesma origem podem acessá-los.
- Não utilize esta versão para guardar senhas, documentos, dados bancários, informações médicas ou outros dados altamente sensíveis.
- Em computadores compartilhados, encerre a sessão do sistema operacional e proteja o perfil do navegador.
- Limpar os dados do site no navegador pode apagar os agendamentos. Faça cópias de segurança antes de limpar o armazenamento.
- Esta versão é um MVP local, não um sistema multiusuário com autenticação e banco de dados protegido.

## Tecnologias utilizadas

- Angular
- TypeScript
- HTML
- CSS
- LocalStorage
- Git e GitHub para versionamento do código.

## Requisitos

- Node.js e npm instalados.
- Angular CLI compatível com a versão do projeto.

## Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/FelipeTiciano/gabriela-pobeda-tattoo.git
   ```

2. Entre na pasta do projeto:

   ```bash
   cd gabriela-pobeda-tattoo
   ```

3. Instale as dependências:

   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:

   ```bash
   npx ng serve
   ```

5. Acesse `http://localhost:4200/` no navegador.

## Testes e compilação

Para executar os testes configurados no projeto:

```bash
npx ng test
```

Para gerar a compilação:

```bash
npx ng build
```

## Contexto do projeto

A aplicação foi concebida como um MVP para apoiar a rotina administrativa de um estúdio de tatuagem, reduzindo a dependência de anotações manuais e facilitando o acompanhamento dos agendamentos.

## Autor

Projeto acadêmico desenvolvido para a disciplina Projeto de Software.
