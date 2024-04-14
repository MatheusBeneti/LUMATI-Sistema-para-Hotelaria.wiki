# Introdução (Home)

LUMATI é um sistema desenvolvido para gerenciar quartos de um hotel. Este projeto é criado com o propósito de estudo de APIs, Sprint Boot e padrões de projetos. Ele pode é utilizado na hora em que o cliente vai fazer o check-in ou check-out em algum hotel. Tem o intuito de otimizar o processo de reserva, melhorar a eficiência operacional, proporcionar uma experiência aprimorada para hóspedes. O projeto inclui funcionalidades como cadastro de um novo cliente, fazer a reserva de um quarto para um cliente, check-out de um cliente, ver clientes cadastrados e ver quartos ocupados.

## Motivação
Decidimos criar este projeto com o intuito de melhorar o gerenciamento de quartos de hotéis, sendo por problemas existentes como a demora em reservar alguem quarot de hotel, impacto nos hóspedes que ficam menos tempo esperando para reservar um quarto e tambem para uma melhor gestão da hoteleira.

## Padrões de Projeto
Padrões de Projeto que foram utilizados: 

### Builder: Auxilia na criação de um hóspede.
Com ajuda da Interface ClientBuilder e da classe ClientBuilderImpl, cadastramos os clientes.
<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/2b26576b-8bd0-4324-9fc7-6e192aabd912)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/0550c515-9a68-48c9-8120-b298fac501c2)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/799bcfbd-88ab-4b02-ae9f-62c9f0d3b3d2)

### Decorator: Com ele temos a possibilidade do hóspede querer ou nçao café da manhã no hotel.
Por meio da Interafce RoomDecorator podemos decorar o quarto para adicionar o café da manhã caso o hóspede deseje. 
<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/bda4a834-1dc1-4f1a-b073-7aadd76d8335)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/1c46bf01-11da-4451-b19d-a65fa449934a)

### Factory: Com esse padrão de projeto criamos os tipos diferentes de quarto.
Temos três diferentes tipos de quarto, o quarto simples que conta apenas com a taxa diaria, o quarto de luxo que conta com a taxa diaria e o serviço de quarto e, o quarto presidencial que conta com a taxa diaria, o serviço de quarto e a taxa de ser cobertura.
<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/533e464b-bfcd-40a9-bc11-2500d165660a)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/886e717e-f29a-4826-963c-62496a795fdb)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/416ec8dc-c19d-463a-9c54-0d34a14d6c85)

### State: Esse padrão de projeto altera a variavel que indica se o quarto está sendo ocupado no momento ou não.
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/cfe2f3a2-6e65-4cd3-b869-d43628f88a66)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/610718a1-d452-41b4-9b8d-268169bfc20a)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/a8886e16-5a52-4605-9abb-6b53906e6720)

### MVC: O princípio básico do MVC é a divisão da aplicação em três camadas: a camada de interação do usuário (view), a camada de manipulação dos dados (model) e a camada de controle (controller).
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/1ad11908-9e90-46aa-99b8-44f93a85711b)<br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/fcf96a00-e03a-4880-9b88-58c180d9330a)

## Princípios de Projeto:
### Ocultamento de Informação: 
Como podemos ver todos os atributos de nossas classes são do tipo private, assim proporcionando o encapsulamento, o ocultamento de informação visa proteger os detalhes internos de um módulo ou componente. Isso foi alcançado através interfaces bem definidas, escondendo complexidades desnecessárias e deixando cada módulo com uma responsabilidade clara e limitada. Assim aplicando tambem o principio da Integridade Conceitual e o da Coesão. <br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/de6cec71-73ef-485f-87b7-d513fdce52a6)

## Funcionamento:
Ex: Post na rota /rooms <br>
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/9cc91daf-4336-42c3-b16f-4a085efd5232)

## Framework
### JPA: Spring Data JPA é uma parte do ecossistema Spring que simplifica a interação com bancos de dados relacionais usando a Java Persistence API (JPA).
![image](https://github.com/MatheusBeneti/LUMATI-Sistema-para-Hotelaria/assets/111758048/afc60e3c-248b-4b4c-aa50-639f951e6c01)

### Vantagens e Desvantagens
Como vantagens podemos citar os Princípios de Projeto que ajudam bastante no sistema, juntamente com os Padrões de Projeto e a interface para o usuário que ficou bem fácil de se utilizar e entender.
Como desvantagem talvez a maior seja o aclopamente dos modulos, pois não é possivel criar um quarto sem que um cliente ja esteja cadastrado.

# Conclusão
Finalizando, entendemos a importância de se utilziar os Padrões de Projeto e os Princípios de Projeto, assim como modelar um banco de dados, a construção de API e interface WEB

## Dificuldades Encontradas
O maior desafio foi o da integração dos Padrões de Projeto nesse sistema.
# Autores
Tiago Reis Almeida, Matheus Beneti, Lucas Manzato e Luiz Henrique Martini.

