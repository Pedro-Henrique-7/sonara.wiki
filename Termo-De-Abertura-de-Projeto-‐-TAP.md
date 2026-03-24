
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


#### Observações:
Refere-se a implementação futuras caso as entregas sejam feitas com antecedência e haja tempo adicional.

## Equipe do Projeto

| Nome| Principais Responsabilidades     | Nivel de Autoridade
| :-------- | :------- | :------------------------- | 
| Davi de Almeida | Back-End | Médio |
|Gabriel Cavalcante | Back-End|Médio
|Sidney Aragão |Mobile | Médio| 
| Yuri Silva| Front-End |Médio |
| Pedro Henrique| Banco de Dados|  Médio| 


### Observações 
Todos serão responsaveis pelo conjunto de funcionalidades do projeto, porém cada integrante da equipe será especialista no que foi previamente dito na tabela acima.

## Gerente do Projeto

Haverá um processo onde o gerente de projetos irá mudar conforme mudam as sprints. 

Gerente Atual: Sidney Campos Aragão. 24/03/2026

## Patrocinadores
Professores: Jpão Meyer, Fernando Leonid, Marcel Teixeira, Yuri Komuta

## Premissas e Restrições

### Premissas 
- O Projeto deve ser desenvolvido dentro do prazo de 3 meses
- As tecnologias devem ser (JavaScript, Node.js, Banco de Dados Relacional, etc) são suficientes para atender os requisitos.
- Os usuários terão acesso á plataforma via dispositivos móveis e web
- Colaboração ativa entre os membros da equipe

### Restrições
- O recursos financeiros não podem ser ultrapassados


## Entregaveis

- [ ] TAP (Termo de Abertura de Projetos)
- [ ] Documento de Requisitos Funcionais e Não Funcionais
- [ ] Protótipos de Baixa Fidelidade
- [ ] Protótipos de Alta Fidelidade
- [ ] Protótipo da Interface (UI/UX)
- [ ] Modelagem do Banco de Dados
- [ ] API Back-End funcional
- [ ] Documentação Swagger
- [ ] Aplicação Mobile/Web funcional
- [ ] Sistema de autenticação de usuários
- [ ] Módulo de usuários
- [ ] Módulo de criação e gerenciamento de eventos
- [ ] Módulo de contratação de artistas
- [ ] Testes de Software
- [ ] Documentação final do projeto


## Marcos

| Marcos                                      | Previsão   | Revisão   |
|---------------------------------------------|-----------|-----------|
| Apresentação Pitch                          | 02/03/2026 | 13/03/2026 |
| Protótipo de Baixa Fidelidade               | 09/03/2026 | 13/03/2026 |
| TAP                                         | 27/03/2026 | 31/03/2026 |
| Levantamento de Não Requisitos Funcionais   | 27/03/2026 | 31/03/2026 |
| Levantamento de Requisitos Funcionais       | 27/03/2026 | 31/03/2026 |
| Protótipo de Alta Fidelidade                | 27/03/2026 | 31/03/2026 |

## Riscos

- Atraso no cronograma devido à complexidade do sistema
- Dificuldade na integração entre front-end, back-end e banco de dados
- Falta de experiência da equipe em determinadas tecnologias
- Problemas de comunicação entre os integrantes
- Mudanças de escopo durante o desenvolvimento
- Falhas técnicas ou perda de dados durante o desenvolvimento


## Planos para Mitigação
- Reuniões semanais de alinhamento
- Divisão clara de tarefas
- Uso de versionamento (Git/GitHub)
- Backup frequente do projeto
- Priorização das funcionalidades essenciais

## Fluxo de Caixa do Projeto

