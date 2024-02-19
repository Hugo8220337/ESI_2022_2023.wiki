## Gestão de Funcionários:

![Gestao_de_Funcionarios svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/5abc84ca-019d-40d4-a673-c3fcf6cffa05)


<details>
<summary>
Inserir Funcionário
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Inserir Funcionário</th>
</tr>
<tr>
<td>Atores</td>
<td>Administrador</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* O Administrador deve ter a sessão iniciada.
* <span dir="">A base de dados deve estar operacional e acessível para armazenar as informações de um novo funcionário.</span>
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

1. <span dir="">O Administrador dirige-se à secção “Documents” no menu principal, e clicar na opção “Add Employee”;</span>
2. <span dir="">O sistema exibe um formulário para a adição de um novo funcionário.</span>
3. <span dir="">O Administrador preenche os campos obrigatórios no formulário, como: informação pessoal e de contacto do funcionário;</span>
4. <span dir="">Os dados inseridos pelo administrador vão ser analisados pelo sistema, de forma a garantir que todos os campos obrigatórios estejam devidamente preenchidos;</span>
5. <span dir="">O sistema realiza uma verificação na base de dados de forma a evitar campos únicos duplicados (Ex: NIF) com base nas informações fornecidas;</span>
6. <span dir="">O Administrador confirma os dados fornecidos e regista um novo funcionário;</span>
7. <span dir="">O sistema armazena as informações do funcionário na base de dados;</span>
8. <span dir="">O sistema exibe uma mensagem de a dizer que um novo funcionário foi adicionado;</span>
9. <span dir="">Finaliza o Processo.</span>
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>

<span dir="">No passo 4, caso os dados não tenham sido devidamente preenchidos.</span>

* <span dir="">O sistema irá exibir uma mensagens de erro ao lado dos campos relevantes e solicita que o Administrador corrija as informações, para poder prosseguir</span>.

<span dir="">No passo 5, caso o sistema tenha detetado algum dado único duplicado na base dados.</span>

* <span dir="">O sistema irá exibir uma mensagens de alerta ao Administrador, e irá notificar que já existe um funcionário com tal informação, e solicitar uma verificação antes de adicionar um novo funcionário.</span>
</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

## Gestão de Pedidos:

![GestaoPedidosUseCases svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/b76126c3-5c2d-4925-9e2e-0107f30560d1)

<details>
<summary>
Criar Pedido
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Criar Pedido</th>
</tr>
<tr>
<td>Atores</td>
<td>

Funcionário

<span dir="">Funcionário dos recursos humanos responsável pela resposta</span> de pedidos
</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* <span dir="">O </span>Funcionário <span dir="">deve ter a sessão iniciada.</span>
* <span dir="">A base de dados deve estar operacional e acessível para armazenar as informações de um novo pedido.</span>
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

 1. <span dir="">O funcionário dirige-se à secção de pedidos na aplicação;</span>
 2. <span dir="">O sistema apresenta as opções de pedidos;</span>
 3. <span dir="">O funcionário seleciona a opção "Pedido de Férias".</span>
 4. <span dir="">O sistema apresenta um formulário com a informação necessária para um pedido de férias.</span>
 5. <span dir="">O funcionário preenche os campos obrigatórios (Ex: data de inicio e fim)</span>
 6. <span dir="">O sistema vai verificar se todos os campos obrigatórios foram preenchidos.</span>
 7. <span dir="">Com todos os campos preenchidos, o funcionário clica na opção de enviar peido</span>
 8. O pedido irá ser guardado na base de dados
 9. O funcionário dos recursos humanos responsável pela resposta ao tipo de pedidos selecionado, receberá uma notificação na caixa de entrada a dizer que existe um novo pedido
10. <span dir="">O sistema processa o pedido de férias e exibe uma mensagem de sucesso ao funcionário.</span>
11. <span dir="">O pedido de férias é encaminhado para a aprovação</span>;
12. Finalizar Processo.
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>

<div>

<span dir="">No passo 6, caso o funcionário não tenha preenchido algum campo obrigatório</span>

</div>
<div>

* <span dir="">É exibida uma mensagem ao lado do campo que não foi preenchido a dizer que falta informação lá</span>.

</div>
<div>

<span dir="">No Passo 3, envés de escolher um pedido de férias, o funcionário escolher um pedido de pagamento de despesa ou justificação de falta</span>

</div>
<div>

* No passo 4, envés de ser exibido um formulário com a informação para um pedido de férias, será exibido um formulário condizente com o tipo de pedido que o funcionário escolher

</div></td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

## Gestão de Formações:

![GestaoFormacoes svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/e2b7ec47-e7d0-4be1-858e-5bc891c9c132)

<details>
<summary>
Criar Formação
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Criar Formação</th>
</tr>
<tr>
<td>Atores</td>
<td>

* Funcionário dos recursos humanos
* Funcionário<span dir=""> </span>que será convidada a participar da formação.
</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* <span dir="">O funcionário dos recursos humanos deve ter a sessão iniciada.</span>
* <span dir="">A base de dados deve estar operacional e acessível para armazenar as informações de uma nova formação.</span>
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

 1. O funcionário dos recursos humanos responsável por criar formações seleciona a opção "Criar Formação" na aplicação
 2. O sistema vai exibir um formulário para preencher com os detalhes essenciais de uma formação (Ex: descrição, data de começo e fim e numero de horas)
 3. O funcionário dos recursos humanos responsável por criar formações preenche todos os campos de preenchimento obrigatório no formulário.
 4. O sistema vai validar os dados inseridos para garantir que todos os campos de preenchimento obrigatório estejam devidamente preenchidos e que não haja inconsistências (Ex: datas passadas).
 5. O sistema armazena as informações da formação na base de dados
 6. O sistema vai enviar convites de participação por e-mail aos funcionários selecionados, informando-os a que uma formação foi agendada.
 7. Os funcionários recebem os convites de participação no e-mail.
 8. Os funcionários respondem aos convites por e-mail, indicando sua intenção de participar ou não da formação.
 9. O sistema registra as respostas dos funcionários em relação à participação na formação.
10. O funcionário dos recursos humanos responsável por criar formações recebe as respostas dos funcionários e obtém uma visão geral das confirmações dos convites de participação;
11. Finalizar Processo.
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>

No passo 4, caso os campos não tenham sido preenchidos corretamente, ou simplesmente não preenchidos.

* O sistema irá exibir uma mensagens de erro ao lado dos campos relevantes e solicita que o responsável pela criação de formações corrija as informações, para poder prosseguir.
</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

## Gestão de horas de trabalho:

![GestaoHorasTrabalho svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/6b90b63f-f17d-4205-93c7-ec84babee0bf)

## Sistema de Integração:

![SistemaIntegracaoUseCases svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/b0678cdd-2769-4aa3-a0af-77875fc20625)

<details>
<summary>
Manual do Colaborador e Políticas da empresa
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Manual do Colaborador e Políticas da empresa</th>
</tr>
<tr>
<td>Atores</td>
<td>Sistema</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* A base de dados deve estar operacional e acessível para armazenar as informações de uma nova formação.
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

1. Um novo funcionário é adicionado à aplicação, e o processo de onBoarding é iniciado pelo sistema;
2. O sistema irá acessar a base de dados e pedir o manual de do colaborador e políticas da empresa mais recentes;
3. A base de dados retorna os dois documentos;
4. O sistema de integração, irá enviar para o email do novo funcionário os dois documentos, e <span dir="">disponibilizará</span> os mesmos na aplicação .
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>Não Aplicável</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

<details>
<summary>
Atribuir Mentores a funcionário
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Atribuir Mentores a funcionário</th>
</tr>
<tr>
<td>Atores</td>
<td>Sistema</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* A base de dados deve estar operacional e acessível para armazenar as informações de uma nova formação.
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

1. Quando um funcionário é adicionado, o sistema irá começar o onBoarding;
2. O sistema irá pedir à gestão de funcionários para aceder à base de dados para receber os funcionários disponíveis para serem mentores com o mesmo cargo no funcionário adicionado;
3. A gestão de Funcionários irá fazer o pedido à base dados para devolver os funcionários disponíveis para serem mentores;
4. A Gestão de Funcionários irá retornar os funcionários devolvidos pela base de dados;
5. O sistema de integração irá escolher o funcionário para ser o mentor do funcionário recém criado;
6. O sistema irá fazer retornar para a gestão de funcionários o funcionário selecionados para ser o mentor
7. A gestão de Funcionários irá guardar na base de dados o mentor para o novo funcionário;
8. O mentor será salvo na base de dados, e irá ser retornada uma mensagem de sucesso para o Sistema de integração;
9. O sistema de Integração irá mandar um email para o novo funcionário a dizer o mentor que lhe foi atribuído;
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>Não Aplicável</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

<details>
<summary>
Atribuir Formações Obrigatórias
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Atribuir Formações Obrigatórias</th>
</tr>
<tr>
<td>Atores</td>
<td>

* Sistema
* Recursos Humanos
</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* A base de dados deve estar operacional e acessível para armazenar as informações de uma nova formação.
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

 1. Quando um novo funcionário é criado, o sistema de integração irá iniciar o onBorading, e fazer um pedido à base de dados a partir da gestão de formações para que esta lhe devolva as formações obrigatórias que todos os funcionários da empresa devem fazer;
 2. A gestão de formações irá fazer um pedido à base de dados apara obter <span dir="">as formações obrigatórias</span>;
 3. A base de dados devolve as formações obrigatórias à gestão de formações;
 4. A gestão de formações adiciona as formações obrigatórias ao novo funcionário e notifica o sistema de integração;
 5. O sistema de Integração notifica o novo funcionário a partir da aplicação sobre a formação que lhe foi atribuída, para que este afirme se vai à formação ou não;
 6. O Funcionário clica na opção a aplicação a afirmar que vai à formação;
 7. A gestão de formações vai verificar a resposta;
 8. A gestão de formações inscreve o novo funcionário à formação obrigatória;
 9. A gestão de formações irá notificar o Sistema de integração a dizer que a inscrição foi efetuada com sucesso;
10. O sistema de integração irá enviar um email ao novo funcionário a dizer que ele foi inscrito na(s) formações;
11. Finalizar Processo.
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>

No passo 6, caso o funcionário responda que não pode ir à(s) formações:

1. Os recursos humanos ião ser notificados que o novo funcionário não pôde participar numa das formações obrigatórias da empresa
</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
</table>

</details>

## Gestão de Salários:

![GestaoSalarios svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/bb71d8d1-c766-4259-8fd2-8bcd34d30adc)

<details>
<summary>
Processar relatórios de salário
</summary>

<table>
<tr>
<th>Nome do Use Case</th>
<th>Processar relatórios de salário</th>
</tr>
<tr>
<td>Atores</td>
<td>Sistema e Contabilidade</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>

* Deve estar no começo do mês para que este sistema processo se ative.
* A base de dados deve estar operacional e acessível para armazenar as informações de uma nova formação.
</td>
</tr>
<tr>
<td>Fluxo Típico</td>
<td>

1. O sistema deteta que se chegou a um novo mês e vai iniciar o processo de processamento de salário;
2. O sistema vai buscar toda os registos dos funcionários à gestão de funcionários;
3. O sistema vai buscar toda a informação de absentismo do mês passado de cada funcionário à gestão de absentismo (Ex: quantas vezes um funcionário faltou, se está de licença, se está de férias, etc...);
4. Com toda a informação do funcionário e da sua assiduidade, o sistema vai gerar os salários para cada funcionário, levando em consideração toda a sua informação de pagamento e de absentismo;
5. Após calcular o salário bruto de todos os funcionários, vão ser aplicados os impostos ao salário desse mês;
6. Com o salário líquido calculado para todos os funcionários, serão gerados relatórios de pagamento;
7. Os relatórios de pagamento dos funcionários vão ser guardados na base de dados;
8. Para finalizar, após os relatórios de pagamento serem guardados na base de dados, eles serão enviados para a contabilidade, que é um sistema externo encarregue do pagamento dos salários.
</td>
</tr>
<tr>
<td>

Fluxos

Alternativos
</td>
<td>Não aplicável</td>
</tr>
<tr>
<td>

Extensões do

Use case
</td>
<td>Não aplicável</td>
</tr>
<tr>
<td>Pós condições</td>
<td>Os relatórios de pagamento serão guardados com sucesso na base de dados e enviados para a contabilidade</td>
</tr>
</table>

</details>

## Gestão de Férias e Absentismo:

![Gestao_de_Ferias_e_Absentismo svg drawio](https://github.com/Hugo8220337/ESI_2022_2023/assets/148533705/9d23b2dc-7d80-4d7a-9868-d296a80744f4)