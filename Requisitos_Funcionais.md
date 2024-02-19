## Gestão de Funcionários:

<details>
<summary>
Definição
</summary>
O sistema deve ter a habilidade de manipular e armazenar, efetivamente, informação relativa a funcionários, ambos dentro, e fora da aplicação.Toda a informação armazenada na gestão de funcionários, será usada em outros requisitos funcionais, como por exemplo, na gestão de formações.A gestão de funcionários tem o papel vital de permitir a manipulação de informação relativa a um funcionário, que existe não só para ser usada ao longo de todos os processos do programa, mas também para auxiliar o trabalho dos recursos humanos no que toca a processos de análise, tomada de decisões, e resolução de complicações, relativamente à força de trabalho na sua totalidade.
</details>

<details>
<summary>
Registo de funcionários
</summary>

* **Id:** RFGF-01;
* **Descrição:** A aplicação terá um processo para a adição de um funcionário a base de dados da empresa. Esta funcionalidade permite que pessoal autorizado insira e armazene de maneira fácil as informações pertinentes relacionadas aos novos empregados.Através de uma interface, utilizadores designados poderão inserir toda a informação, como identificação pessoal, informações de contacto, histórico de emprego e outros dados relevantes necessários para a gestão eficaz de funcionários.Após a conclusão bem-sucedida do processo de inserção de dados, o sistema armazenará sistematicamente as informações do funcionário na base de dados centralizado, permitindo a recuperação e utilização eficientes dos dados do funcionário para operações subsequentes de RH;

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:**
* Controlo de Acesso: Implementar métodos para a atribuição de permissões e para controlar o acesso à funcionalidade de adição de funcionários. Confirmar que apenas funcionários autorizados tenham acesso a realizar essa tarefa;
* Campos Obrigatórios: Identificar e definir campos essenciais que têm de ser preenchidos durante o processo. Certificar de que informações vitais, como identificação pessoal, detalhes de contrato e status de emprego, sejam de preenchimento obrigatório para evitar registos incompletos.
* Prevenção de duplicados: Implementar métodos para evitar instâncias duplicadas, comparando as informações do novo funcionário com os existentes na base de dados. Alertar o utilizador caso um possível duplicado seja identificado para evitar informação redundante na base de dados;

</details>

<details>
<summary>
Atualização de informação de funcionários
</summary>

* **Id:** RFGF-02;
* **Descrição:** Através da interface da aplicação, os utilizadores autorizados terão a capacidade de aceder e editar informação relativa a qualquer funcionário, como dados de contacto, historial de emprego, informações pessoais outra qualquer outra informação relevante necessária para a gestão adequada dos funcionários.

O processo de atualização de informações do funcionário contribui para a manutenção de registos precisos e atualizados, com o objetivo de apoiar uma melhor gestão de todo o quadro de funcionários.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* Controlo de Acesso: Utilizar métodos para atribuir permissões e para controlar o acesso à funcionalidade de atualização da informação de funcionários. Confirmar que apenas pessoal autorizado possa realizar essa tarefa;
* Tratamento de Erros: Utilizar métodos robustos para o tratamento de erros para lidar com quaisquer erros ou inconsistências nos dados. Mostrar mensagens de erro claras e objetivas para orientar o utilizador na resolução de problemas encontrados durante o processo;

</details>

<details>
<summary>
Pesquisa de Funcionários
</summary>

* **Id:** RFGF-03;
* **Descrição:** Através da interface, deverá haver uma ferramenta de pesquisa para facilitar a localização rápida de registos de funcionários dentro da base de dados da empresa. Esta funcionalidade permite que os utilizadores pesquisem e obtenham acesso aos dados dos funcionários com base em critérios específicos;

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* Controlo de Acesso: Utilizar métodos para atribuir permissões e para controlar o acesso à funcionalidade de atualização da informação de funcionários. Confirmar que apenas pessoal autorizado possa realizar essa tarefa;
* Pesquisa por campo: Utilizar métodos que permitam ao utilizador personalizar os resultados da sua pesquisa com base em necessidades específicas;
* Integridade dos Dados: Assegurar que os dados retornados na pesquisa estejam atualizados e precisos. É de evitar que a ferramenta retorne registos desatualizados (que foram atualizados no passado por funcionários autorizados);

</details>

## Sistema de Integração:

<details>
<summary>
Definição
</summary>
O sistema de integração, também conhecido como OnBoarding, refere-se a um conjunto de processos com o objetivo de acolher e integrar, de maneira adequada, um novo funcionário à organização. Durante este processo de integração, o novo funcionário tem uma atenção reforçada por parte da aplicação, e é lhe atribuído um "OnBoarding progress " onde o novo empregado terá acesso a informações e recursos necessários para a sua boa integração no contexto laboral.Dentro deste requisito serão descritos os processos mais importantes do OnBoarding, começando primeiramente com a atribuição de mentores ao novo funcionário. O papel de mentor é o de orientar, apoiar e transmitir conhecimentos relevantes ao trabalho a ser desenvolvido.Além de mentores, também serão atribuídas ao novo empregado, formações e apresentações de caráter obrigatório. As formações obrigatórias serão definidas pelos recursos humanos e têm como objetivo instruir o funcionário para que o mesmo possa desenvolver de forma eficiente, e de acordo com as normas da empresa, o seu trabalho.Já as apresentações de caráter obrigatório, têm como objetivo de apresentar o novo empregado à sua equipa, a todos os departamentos, e outros membros da organização, facilitando assim a integração do funcionário na empresa. Poderão também haver apresentações sobre os valores, história e objetivos da empresa.
</details>

<details>
<summary>
Recursos de Boas-vindas
</summary>

* **Id:** RFSI-01;
* **Descrição:** A aplicação deve detetar se um funcionário é novo ou não, tendo em conta á quanto tempo este trabalha na empresa. Após esse processo, será disponibilizado na aplicação um pacote de boas-vindas, onde são expostas que formações o novo empregado terá de realizar, quem são os seus mentores e outras apresentações que a empresa em específico ache pertinente demonstrar.
* **Prioridade:** 4;
* **Estado:** Fechado;
* **Restrições:**
* novo-funcionário: Após um período a ser definido pela empresa cliente, entre 3 a 6 meses por norma, o funcionário deixa de ser um "novo funcionário", perdendo assim, acesso à parte de integração no sistema;
* tracking Integração: o sistema de integração terá um campo que mede o progresso, em percentagem, do funcionário ao longo da sua adaptação. O funcionário avançará em progresso sempre que completar por exemplo, uma formação obrigatória;

</details>

<details>
<summary>
Manual do Colaborador e Políticas da empresa
</summary>

* **Id:** RFSI-01;
* **Descrição:** O sistema deve fornecer aos novos funcionários acesso ao manual do colaborador, políticas e procedimentos da empresa;
* **Prioridade:** 4;
* **Estado:** Fechado

</details>

<details>
<summary>
Formação de acordo com o cargo
</summary>

* **Id:** RFSI-01;
* **Descrição:** O sistema deve permitir a atribuição de formações específicas com base no cargo a ser ocupado pelo novo funcionário. Isto garante que cada colaborador receba o treino adequado e relevante para desenvolver as suas responsabilidades perante a empresa;
* **Prioridade:** 4;
* **Estado:** Fechado
* **Restrições:**
* Controlo de acesso: Utilizar métodos para atribuir permissões e para controlar o acesso à funcionalidade de atribuir cargo de funcionários. Confirmar que apenas pessoal autorizado possa realizar essa tarefa, nomeadamente, verificar que o funcionário pertence aos recursos humanos;

</details>

## Processamento de pedidos:

<details>
<summary>
Definição
</summary>
O sistema de pedidos é uma parte essencial do programa, que permite que os funcionários criem solicitações com base em documentos base específicos fornecidos pelo departamento de Recursos Humanos.Este sistema tem como objetivo agilizar o processo de solicitação de diversos recursos ou serviços relacionados às necessidades dos funcionários, e facilita também o processo de resposta por parte dos recursos humanos.Através da interface fornecida pela aplicação, qualquer funcionário tem a capacidade de selecionar o tipo de pedido que o mesmo pretende realizar, e após a seleção do mesmo, apenas terá de preencher os campos necessários no documento disponibilizado antes de enviar o requerimento para os recursos humanos.Dependendo do tipo de pedido, diferentes fluxos podem ser aplicados. Por exemplo, um pedido de aprovação férias pode ter que exigir aprovação por parte do funcionário encarregado, enquanto um pedido de justificação de falta injustificada pode exigir a aprovação dos de recursos humanos.
</details>

<details>
<summary>
Envio de pedido
</summary>

* **Id:** RFSN-01;
* **Descrição:** Deverá permitir a um funcionário qualquer, através da interface da aplicação, acesso à funcionalidade de criar pedido.

Após aceder à mesma, o funcionário será apresentado com um "menu" de opções, uma das quais deve ser o pedido que ele pretende realizar. Caso não exista, o mesmo apenas poderá tratar do problema indo fisicamente aos recursos humanos.A seguir à seleção do tipo de pedido, o funcionário terá de preencher todos os campos necessários e se necessário adicionar qualquer anexo em formato texto, imagem ou vídeo.Dada por terminada a tarefa, o funcionário deverá proceder então ao envio do pedido, recebendo após uma mensagem de sucesso ou erro, caso o mesmo ocorra;

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* **Preenchimento obrigatório:** Apenas é possível concluir e enviar um pedido quando todos os campos necessários no documento selecionado pelo funcionário estiverem preenchidos.

</details>

<details>
<summary>
Caixa de entrada Recursos Humanos
</summary>

* **Id:** RFSN-02;
* **Descrição:** Os pedidos são guardados numa base de dados centralizado ou num repositório seguro dentro da aplicação. Esta abordagem garante que todos os pedidos sejam acessíveis para consulta e análise pelos funcionários dos recursos humanos responsabilizados por responder às solicitações.Os mesmos devem ser guardados de acordo com classificações, com o objetivo de facilitar a organização e agilizar o processo de resposta a cada pedido.;

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* Controlo de acesso: Utilizar métodos para verificar que apenas funcionários dos recursos humanos têm acesso à caixa de entrada e consulta de pedidos;

</details>

## Gestão de Formações:

<details>
<summary>
Definição
</summary>
A gestão de formações é uma funcionalidade do sistema que permite à empresa planear, gerir, e acompanhar formações e oferecer as mesmas aos seus empregados. Esta funcionalidade tem como objetivo facilitar o processo de desenvolvimento profissional, garantindo que os funcionários recebam todo o treino necessário, e que os registos do mesmo possa ser organizado dentro da aplicação.Envolve funcionalidades que permitem a criação, agendamento, acompanhamento e avaliação de várias formações. A gestão de formações visa servir como ponte entre qualquer processo relativo à relação entre funcionário e treino profissional por parte da empresa.
</details>

<details>
<summary>
Agendamento de formações
</summary>

* **Id:** RFGFR-01;
* **Categoria:** Gestão de Formações;
* **Descrição:** Os responsáveis pela criação de formações podem usar esta funcionalidade para criar formações através do input de dados como data de inicio, data de fim, titulo, descrição, etc.. Devem também acrescentar os formadores à formação antes de poderem enviar convites de participação aos funcionários à qual querem dirigir uma dada formação.Os funcionários alocados para uma formação, receberão um email ao qual devem responder com a sua intenção de participação.A lista de funcionários a estarem inscritos numa formação envolve o processo de identificar as necessidades de treino com base nos cargos específicos, e requisitos da organização. Este mesmo processo deve ser feito pelos recursos humanos, fora da aplicação.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* Controlo de acesso: Utilizar métodos para verificar que apenas funcionários autorizados a criar formações tenham acesso a este campo;
* Tratamento de Erros: Utilizar métodos robustos para o tratamento de erros para lidar com quaisquer inconsistências nos dados (como datas que já passaram). Mostrar mensagens de erro claras e objetivas para orientar o utilizador na resolução de problemas encontrados durante o processo;
* Controlo de privacidade: Garantir que apenas os funcionários que são convidados a ir a uma formação tenham acesso ao convite de presença;

</details>

<details>
<summary>
Acompanhar progresso da formação
</summary>

* **Id:** RFGFR-02;
* **Categoria:** Gestão de Formações;
* **Descrição:** Os responsáveis pelas formações podem usar esta funcionalidade para consultar qualquer tipo de informação de um funcionário em específico relativa às formações em que este tenha participado. Informações como presenças, aproveitamento e outro ficarão associados com o perfil de funcionário nos seus documentos.Esta funcionalidade engloba todas as informações sobre as formações concluídas, certificados obtidos, avaliações, datas de participação,etc.;

* **Prioridade:** 3 (Necessário);
* **Estado:** Fechado
* **Restrições:**
* Controlo de acesso: Utilizar métodos para verificar que apenas funcionários autorizados tenham acesso a este campo;
* Controlo de privacidade: Garantir que funcionários sem autorização não têm acesso ao histórico de formações de outros funcionários.

</details>

## Gestão de absenteísmo:

<details>
<summary>
Definição
</summary>
O requisito funcional " Gestão de absenteísmo " é destinado a atribuir ao sistema a capacidade de manter um histórico e gerir efetivamente qualquer tipo de ausência por parte dos trabalhadores dentro da aplicação.Este requisito possui os vários tipos de ausência que existem, desde faltas injustificadas a licenças (sejam estas médicas, de férias ou pessoais); para o registo de licenças, o funcionário deverá usar a funcionalidade de pedido oferecida pela aplicação.Idealmente, o sistema deve manter um histórico atualizado das ausências de todos os funcionários e garantir que o mesmo possa ser usado para efetivos cálculos de salário.O objetivo deste requisito é de tornar mais rápida o processo de solicitação para licenças, gerir ausências laborais e garantir a conformidade com as políticas da empresa de modo a otimizar o aproveitamento da força laboral.
</details>

<details>
<summary>
Registo de entradas e saídas
</summary>

* **Id:** RFGA-01;
* **Descrição:** A aplicação terá de funcionar em conjunto com um leitor de cartões no local de trabalho. Ao dar entrada, o funcionário deverá picar ponto e ao sair, deverá voltar a picar. No final do dia, a informação será transferida para a base de dados da aplicação, onde por sua vez ficarão marcadas as entradas e saídas, assim também como qualquer falta injustificada.

Acaso de esquecimento do cartão, deverá ser feito um pedido aos Recursos humanos a avisar da situação, ou a mesma deverá ser resolvida fora do escopo da aplicação.;

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado
* **Restrições:**
* Atribuição de Cartão: Todos os funcionários deverão ter um cartão associado a si, e deverão carregar o mesmo sempre que se encontram no trabalho.

</details>

<details>
<summary>
Pedido de Justificação de Falta
</summary>

* **Id:** RFGA-02;
* **Descrição:** Deve ser possível a qualquer funcionário com registo efetuado na base de dados efetuar um pedido de justificação de falta, dentro de um período especifico. O mesmo ficará registado na base de dados e deverá ser autorizado ou recuso pelos recursos humanos;
* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:** O funcionário apenas poderá fazer o pedido antes do dia que irá faltar, ou até 3 dias úteis depois da sua falta;

</details>

<details>
<summary>
Aprovação de falta
</summary>

* **Id:** RFGA-03;
* **Descrição:** Sempre que um pedido de justificação de falta for inserido por um funcionário, os recursos humanos receberão uma notificação para aprovarem ou não a justificação de falta;
* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:** Apenas os recursos humanos devem ter acesso a esta função;

</details>

<details>
<summary>
Inserção de informação sobre Ausências
</summary>

* **Id:** RFGA-04;
* **Descrição:** Os recursos humanos deverão ter a possibilidade de preencher justificações de faltas e fazer upload de documentos como baixas médicas, dias consecutivos (no caso de absentismo causado por luto), emergência familiar e doações de sangue.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:**
* Documentos: Os recursos humanos devem ter documentação de que receberam contacto por parte da entidade trabalhadora. Qualquer formulário preenchido sem a devida documentação deve ficar em estado não finalizado;
* Controlo de acesso: Utilizar métodos para verificar que apenas funcionários autorizados tenham acesso a este campo;
* Controlo de privacidade: Garantir que funcionários sem autorização não têm acesso à documentação fornecido por parte do funcionário que faz o pedido.

</details>

## Processamento de Salários:

<details>
<summary>
Definição
</summary>
O requisito funcional Processamento de salários engloba o processo de calcular o salário a ser pago a um dado funcionário, criar um relatório com a informação necessária, e enviar o mesmo à contabilidade, que é considerada um sistema exterior à aplicação.Para isto, o processamento de salários utiliza informação obtida através de outros requisitos, como o registo de presenças, horas trabalhadas, informações fiscais e quaisquer outros dados necessários ao cálculo de salários.O sistema deve conter vários membros do relatório de pagamento, como salário base, horas extras a ser pagas, bónus, deduções e benefícios, e ao mesmo tempo atender a todos os requisitos legais e regulamentos aplicáveis.Além disso, o requisito de processamento de salários engloba a criação de relatórios detalhados que resumem a remuneração dos funcionários. Estes relatórios devem ser criados no formato designado para serem compatíveis com o sistema externo.
</details>

<details>
<summary>
Atualizar Informações de Pagamento
</summary>

* **Id:** RFGS-01;
* **Descrição:** O funcionário dos recursos humanos responsabilizado por manter todos os documentos atualizados, deve ter a possibilidade de atualizar os detalhes de um funcionário diretamente relacionados com o cálculo do seu salário. Ou seja, deve-lhe ser possível atualizar informações relativas a salário base, bónus, agregado familiar e etc.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:**
* Documentos: Os recursos humanos devem ter a documentação necessária para realizar esta operação;
* Controlo de acesso: Utilizar métodos para verificar que apenas funcionários autorizados tenham acesso a este campo;
* Controlo de privacidade: Garantir que funcionários sem autorização não têm acesso à documentação no perfil de outros funcionários.

</details>

<details>
<summary>
Cálculo de salários
</summary>

* **Id:** RFGS-02;
* **Descrição:** O processo de calcular um salário será feito da seguinte maneira.1ª recolha de dados: O sistema recolherá todos os dados precisos para o cálculo do salário, como horas trabalhadas, presenças, salário por hora, bónus, deduções, e quaisquer outras informações importantes para a remuneração do funcionário.2º Cálculo das horas trabalhadas: Com base com a informação na base de dados que guarda a entrada e saída dos funcionários, o sistema calculará o número de horas trabalhadas relativas a um mês, tendo em conta das horas quantas destas foram trabalhadas como horas extras, e quais foram realizadas em turnos de trabalho especiais.3º Deduções e impostos: O sistema aplicará as deduções legais e acordadas, e calculará o défice a realizar do salário tendo em conta os impostos que o funcionário tem, legalmente, que pagar.4º Cálculo do salário líquido e ilíquido: O sistema realiza os cálculos finais para determinar o valor líquido e ilíquido do salário, tendo em conta o processo que está para trás.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:** Este processo é automático.

</details>

<details>
<summary>
Gerar e enviar relatórios sobre vencimentos à contabilidade
</summary>

* **Id:** RFGS-03;
* **Descrição:** Tendo em conta o requisito anterior, a partir do cálculo de salários, o sistema fará o seguinte :Criar relatório: O sistema cria um relatório com todos os detalhes que fornecem uma visão abrangente de toda a informação relativo ao salário, que deverá passar à contabilidade com a informação acordada, de modo que seja possível à contabilidade realizar o pagamento ao funcionário.Processamento final: Após revisão e validação dos cálculos, o sistema acaba o processo do relatório de salário e envia os mesmos.

* **Prioridade:** 5 (Essencial);
* **Estado:** Fechado;
* **Restrições:** Este processo é automático.

</details>

