
# SONARA

Termo de Abertura de Projeto - SONARA

## Controle de Versões



| Versão | Data     | Autor | Nota de Revisão
| :-------- | :------- | :------------------------- | :---------|
| 1.0 | 17/03/2026 | Sidney Campos Aragão | Criação e edição do documento|
|x | x|  x| x|
|x |x | x | x|
| x| x |x |x|
| x| x|  x| x|

## Objetivos do Projeto
Nossa aplicação visa estabelecer uma conexão entre artistas, principalmente do ramo musical, e eventos que desejam contratá-los. Além disso, usuários comuns poderão se inscrever, logo, o sistema interliga e organiza este processo de forma inteligente e simples.

## Justificativa do Projeto
Segundo dados do Contec Brasil*¹, a “Economia criativa já representa mais de 3,5% do PIB brasileiro, mas faltam políticas públicas para o setor”, portanto, nossa plataforma busca explorar essa parcela do mercado que se encontra em crescimento, e em um prazo de 3 meses estará em funcionamento, proporcionando agendamento e inscrição de eventos, contratação de profissionais, junto ao networking e reconhecimento.

#### Observações

Observações: 
*¹ CONTEC (Confederação Nacional dos Trabalhadores nas Empresas de Crédito) é uma entidade sindical legítima fundada em 1958, focada em bancários e securitários.


## Tecnologias Utilizadas
O desenvolvimento da plataforma SONARA será realizado utilizando um conjunto de tecnologias modernas, visando desempenho, escalabilidade e facilidade de manutenção. Podemos citar:
### Back-End:
- Node.js → Ambiente de execução JavaScript no servidor
- JavaScript → Linguagem principal para construção da API
- Express.js → Framework para criação de rotas e gerenciamento do servidor
- Prisma ORM → Mapeamento objeto-relacional para integração com o banco de dados
### Front-End:
- HTML5 → Estruturação das páginas
- CSS3 → Estilização da interface
- JavaScript → Interatividade e comunicação com a API
### Mobile:
- Kotlin → Desenvolvimento da aplicação mobile (Android)
 (ou você pode trocar por React Native/Flutter se for o caso)
### Banco de Dados:
- MySQL → Sistema de gerenciamento de banco de dados relacional
### Ferramentas e Tecnologias de Apoio:
- Git & GitHub → Controle de versão e colaboração
- Postman / Insomnia → Testes de API
- Figma → Prototipação e design de interface
- VS Code → Ambiente de desenvolvimento
### Infraestrutura (Opcional / Futuro):
- Hospedagem em nuvem (ex: AWS, Render, Vercel)
- Deploy contínuo (CI/CD)
- Armazenamento de imagens em nuvem
### Segurança:
- Criptografia de senhas (ex: bcrypt)
- Autenticação via JWT (JSON Web Token)
- Validação de dados no back-end

#### Observações
As tecnologias podem sofrer ajustes ao longo do projeto conforme a necesisidade do projeto e evolução da equipe.

## Descrição do Projeto e principais requisitos

Inicialmente, o usuário que desejar utilizar o programa deverá verificar se já possui cadastro. Caso possua, deverá realizar o login; caso contrário, será necessário criar uma conta, podendo se cadastrar como organizador de eventos, artista ou usuário comum.

Após o acesso ao sistema, serão apresentadas três opções de funcionalidades, que variarão de acordo com o tipo de perfil utilizado no login.

### &nbsp;Usuário Comum:
- Visualizar eventos disponíveis na plataforma.
- Ingressar/cancelar inscrição em eventos.
- Seguir outros artistas*¹.
- Agendar/Favoritar eventos (apenas usuários com login).

### &nbsp;Artista:
- Criar e gerenciar portfólio (descrição, especialidades, mídias, etc.).
- Candidatar para participação em eventos.
- Visualizar eventos disponíveis para inscrição.
- Gerenciar agenda de apresentações.
- Interagir com organizadores (propostas/convites).


### &nbsp;Organizador Do Eventos:
- Criar, editar e excluir eventos
- Definir detalhes do evento (data, local, descrição, atrações, etc.).
- Contratar/Selecionar/Contratar artistas na plataforma.
- Gerenciar inscrições de usuários nos eventos.
- Acompanhar lista de participantes e artistas confirmados.

### Requisitos Gerais do Sistema
- Sistema de autenticação (login e cadastro).
- Interface intuitiva e responsiva (web e/ou mobile).
- Integração entre usuários, artistas e organizadores.
- Armazenamento seguro de dados.
- Sistema de busca e filtros (eventos/artistas).
- Possibilidade de expansão futura (ex: avaliações, chat, monetização).

### Diferenciais:
- Centralização do processo de contratação de artistas.
- Facilidade de acesso para novos talentos.
- Incentivo ao crescimento da economia criativa.
- Interface simples e acessível para diferentes perfis de usuários.


Documentos de Requisitos:

***Requisitos Não funcionais***:
https://docs.google.com/document/d/1lQaGfBtVbOsTmnq_gVNblZCgvGlOXSnHT-CY8zYP1pk/edit?usp=sharing

***Requisitos funcionais***:
https://docs.google.com/document/d/1wIVbv6fRNBoGExqkuXdFABhzacfhntlcdd_w2M6toxU/edit?usp=sharing



