Nexo Biblioteca

Uma biblioteca digital desenvolvida com React e Vite, com o objetivo de facilitar a exploração de livros, a realização de empréstimos e o gerenciamento de reservas.

Sobre o projeto

O Nexo Biblioteca é um sistema de biblioteca digital que permite aos usuários explorar um catálogo de livros, pesquisar por título ou autor, filtrar por gênero literário e realizar empréstimos.

O projeto foi desenvolvido como atividade prática do curso técnico em Informática, utilizando conceitos de desenvolvimento web, componentes reutilizáveis, gerenciamento de estados e programação assíncrona.

Funcionalidades

* Catálogo digital com diversos livros.
* Pesquisa por título ou autor.
* Filtro por gênero literário.
* Destaque de livro.
* Realização e devolução de empréstimos.
* Contador de empréstimos ativos.
* Formulário de reserva com validação de e-mail.
* Painel de atividades recentes.
* Alternância entre tema claro e escuro.
* Consulta assíncrona da disponibilidade dos livros.
* Interface responsiva para computadores e dispositivos móveis.

Tecnologias utilizadas

* React 18
* Vite
* JavaScript
* Tailwind CSS v4
* Componentes reutilizáveis no diretório src/components/ui
* HTML5

Como executar o projeto

1. Clonar o repositório

git clone URL_DO_REPOSITORIO

2. Entrar na pasta do projeto

cd NexoBiblioteca

3. Instalar as dependências

npm install

4. Iniciar o servidor de desenvolvimento

npm run dev

O Vite fornecerá um endereço local para acessar a aplicação pelo navegador.

5. Gerar a versão de produção

npm run build

Organização do projeto

NexoBiblioteca/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── ActivityPanel.jsx
│   │   ├── BookCard.jsx
│   │   ├── BookGrid.jsx
│   │   ├── Footer.jsx
│   │   ├── header.jsx
│   │   ├── filterBar.jsx
│   │   ├── LoanPanel.jsx
│   │   ├── ReservationForm.jsx
│   │   └── ui/
│   ├── data/
│   │   └── books.js
│   ├── lib/
│   │   └── eventBus.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md

Decisões técnicas

Componentização

A aplicação foi dividida em componentes independentes, como Header, BookCard, BookGrid, LoanPanel, ReservationForm e ActivityPanel.

Essa organização facilita a manutenção, reutilização e compreensão do código.

Gerenciamento de estados

Foi utilizado o hook useState para controlar informações como:

* Gênero selecionado.
* Texto da pesquisa.
* Livros emprestados.
* Tema da interface.

O hook useMemo é utilizado para otimizar a filtragem do catálogo.

Comunicação entre componentes

O projeto utiliza propriedades (props) para compartilhar dados e funções entre os componentes.

Para o painel de atividades, foi implementado um sistema de eventos baseado no padrão Observer, utilizando o arquivo eventBus.js.

Padrão Observer

O padrão Observer permite que um componente receba notificações quando determinada ação acontece no sistema.

No Nexo Biblioteca, o EventBus possui duas funções principais:

* subscribe: registra uma função para receber eventos.
* emit: envia um evento para os componentes inscritos.

O ActivityPanel utiliza useEffect para se inscrever nos eventos e cancelar a inscrição quando o componente é desmontado.

Representação simplificada:

Empréstimo / Devolução / Reserva
              |
              v
          eventBus
              |
             emit
              |
              v
       ActivityPanel
              |
          subscribe
              |
              v
      Atualiza atividades

Programação assíncrona e Event Loop

A consulta de disponibilidade dos livros utiliza uma Promise e setTimeout, simulando uma operação assíncrona.

No JavaScript, o Event Loop organiza a execução das tarefas.

A ordem de execução é:

1. Call Stack: executa primeiro o código síncrono, como console.log.
2. Microtask Queue: executa as tarefas de Promise, como .then().
3. Macrotask Queue: executa tarefas agendadas com setTimeout.

Assim, quando um código possui console.log, Promise.then() e setTimeout, a ordem esperada é:

console.log('Primeiro')
Promise.resolve().then(() => {
  console.log('Segundo')
})
setTimeout(() => {
  console.log('Terceiro')
}, 0)

Resultado:

Primeiro
Segundo
Terceiro

Isso acontece porque as microtasks são processadas antes das macrotasks após a execução do código síncrono.

Capturas de tela

1. Interface em computador

Adicionar aqui uma captura de tela da página inicial do Nexo Biblioteca em um computador.

2. Interface em dispositivo móvel

Adicionar aqui uma captura de tela demonstrando a responsividade em um dispositivo móvel.

3. Tema escuro

Adicionar aqui uma captura de tela da aplicação utilizando o tema escuro.

Histórico de desenvolvimento

O desenvolvimento foi organizado em seis etapas de commits:

1. Estrutura inicial do projeto.
2. Criação dos componentes do catálogo.
3. Implementação dos filtros e pesquisa.
4. Implementação de empréstimos, devoluções e reservas.
5. Integração do EventBus, painel de atividades e tema escuro.
6. Finalização da documentação e ajustes.

Considerações finais

O desenvolvimento do Nexo Biblioteca permitiu aplicar conceitos importantes de React, JavaScript e desenvolvimento de interfaces responsivas.

Além disso, o projeto possibilitou trabalhar com componentização, gerenciamento de estados, programação assíncrona e o padrão Observer, reunindo esses conhecimentos em uma aplicação funcional.