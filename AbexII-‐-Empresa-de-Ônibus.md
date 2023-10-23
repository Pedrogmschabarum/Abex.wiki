<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
width="70"
height="85"/>
</td>
</tr>
<tr>
</tbody>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ

# ESCOLA POLITÉCNICA

Empresa de ônibus

## Equipe (engenheiro e desenvolvedores):

Patrick Lemes<br />
Pedro Guilherme Merisio Schabarum<br />
Vinicius Caneppelle<br />
Ygor Finger Kappaun<br />

### Chapecó, 26 de outubro de 2023.

***

# Introdução:
## Resumo do Projeto - Descrição textual:

# **Empresa de ônibus**

## Ambientação

***Problema***:
As empresas transporte público não conseguem realizar um gerenciamento do transporte que agrade o usuário final.

***Dor***:
Os clientes/usuários do transporte não se agradam do serviço oferecido.

***Consequência***:
Há muitas falhas quanto aos horários fornecidos pela empresa, a precisão do transporte. Não agradando o cliente final e reduzindo a utilização do serviço.

---

## Solução

Atores:

- Empresa de transporte público.
- Motorista.
- Cliente final.

***Solução***:
Criar um sistema de gerenciamento para as empresas de transporte público, onde elas possam acompanhar e gerenciar todo o processo de experiência de usuário e desenvolver um ambiente mais agradável para o usuário final com a utilização dessas ferramentas.

***Detalhamento da solução***:
Idealmente serão desenvolvidos dois aplicativos e um SaaS para um completo processo de acompanhamento e gerenciamento das informações.

***Aplicativo do Usuário***: O usuário final possui acesso a um aplicativo onde consegue acompanhar em tempo real o deslocamento do transporte público, tem acesso as linhas e horários do transporte, tem acesso ao status do trânsito, capacidade e utilização do transporte e informações gerais sobre o funcionamento no momento atual.

***Aplicativo do Motorista***: O motorista tem um aplicativo onde será realizada a transferência de informações via rede para o gerenciador, plataforma SaaS, que repassa essa informação para o usuário final. Será o meio de localização atual e atualizações de status do transporte.

***SaaS***: É o expositor e gerenciador base da plataforma, nele é possível adicionar informações e ver todas as informações da plataforma. Alterações de detalhes importantes para o funcionamento do transporte. Basicamente pode ser resumido a um sistema de gestão do transporte.

---

## Regra de negócio

**Mercado**:

Empresas de transporte público.

***Proposta de valor***:
Com a solução o cliente, empresa de transporte, percebe valor ao conseguir atrair mais usuários para a utilização do transporte, assim conseguindo realizar um melhor serviço e criar um ambiente melhor para o seu usuário final.

  **Principais funcionalidades**:

  Abaixo estão as principais funcionalidades do sistema, sua visualização é fundamental pois agrega na proposta de valor da solução.

  **Empresa de transporte público**:

  - Acompanhamento em tempo real do transporte em andamento.
  - Gerenciamento facilitado dos horários.
  - Verificação dos horários de pico e fácil manejo para alterações.

  **Usuário final**:

  - Acompanhamento do transporte público em tempo real.
  - Fácil visualização de horários e prévias de chegadas/saídas.
  - Fácil identificação de pontos e rotas do transporte.
  - Fácil identificação da capacidade do transporte.

## Plataforma de desenvolvimento

## Plataforma de operação
É o equipamento do cliente/usuário do sistema.
Descreve-se aqui uma primeira visão das tecnologias para operacionalização do sistema, no
contexto e ambiente do cliente.

## Definições e siglas
Quaisquer siglas utilizadas no domínio do usuário e do vocabulário do usuário. Descreve-se
aqui a definição de todas as siglas, abreviações e termos usados.

## Perspectiva do produto

### Modos de operação

Meios de acesso ao sistema e arquitetura do sistema. Identificam-se aqui os modos requeridos
de operação, tais como: Back-end, Front-end, Móvel, Stand-alone etc.

### Requisitos de adaptação ao ambiente
Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria,
automação, protocolos de comunicação específicos.

Definem-se aqui possíveis requisitos de adaptação do produto aos ambientes particulares onde
ele será implantado. Por exemplo, parâmetros e métodos de configuração requeridos para
ambientes específicos devem ser descritos aqui.

## Funções do produto
Funções básicas: R1.1 , R1.2, R1.3, ...
Identificam-se aqui as principais funções que o produto desempenhará, descrevendo de forma
sintética o objetivo de cada uma.

## Características dos usuários
Identificação da formação dos usuários para suas especialidades no uso do sistema, tal como
ensino-médio, graduação, especialista, engenheiro, doutor.
Descrevem-se aqui as principais características dos grupos de usuários esperados para o
produto, tais como cargo ou função, permissão de acesso, frequência de uso, nível de
instrução, proficiência no processo de negócio e proficiência em informática.

## Restrições
Como Lei Geral de proteção de dados, por exemplo.
Descrevem-se aqui aspectos técnicos e gerenciais que possam limitar as opções dos
desenvolvedores, tais como restrições legais.

## Hipóteses de trabalho
Por exemplo: Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e
de subsistemas. Descrevem-se aqui fatores que não são restrições limitativas do desempenho,
como na subseção anterior, mas fatores cuja alteração requer modificações na ER, como, por
exemplo, versão a ser utilizada do ambiente operacional ou plataforma de desenvolvimento.

# Requisitos específicos

## Interfaces externas
### Visão geral
Tipos de interface, relatórios, gráficos, dashboards.
Descreve-se aqui, de forma detalhada, todas as entradas e saídas do produto.
### Requisitos para interfaces gráficas de usuário
Mockups e wireframes.
Sugere-se, no caso de interfaces gráficas, a inclusão dos seguintes elementos:
a. Um esboço do layout gráfico sugerido para a interface.
b. Uma descrição dos relacionamentos com outras interfaces.
c. Um diagrama de estados/atividades, caso necessário para melhor entender-se o
comportamento requerido da interface.
d. Uma lista dos campos de dados da interface.
e. Uma lista dos comandos da interface.
f. BPM.

## Requisitos funcionais
### Diagramas de casos de uso
Modelo UML de Casos de Uso.
Incluir todos os casos de uso que se pretende implementar em uma liberação. Pode-se incluir
ainda um certo caso de uso e seus relacionamentos, todos os casos de uso para um certo ator.

### Fluxos dos casos de uso
Casos de Uso Expandidos e Diagramas de Atividades.
a. Pré-condições para a realização do caso de uso.
b. Fluxo principal do caso de uso (sucesso), descrito na forma de uma sequência de
passos.
c. Fluxos alternativos do caso de uso.
d. Descrições mais formais, como diagramas de estado ou de atividade, se a
complexidade do caso de uso exigir.
e. Observações.

## Requisitos não-funcionais
### Requisitos de desempenho
Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios.
Requisitos de desempenho devem ser especificados de forma quantitativa e mensurável.

### Requisitos de dados persistentes
Sistemas de gerenciamento de banco de dados e modelo de persistência.
Descrevem-se aqui estruturas lógicas de dados persistentes, que mantém seu valor após a
execução do programa e que sejam usadas pelo produto. Cada estrutura de dados pode ser,
por exemplo, um arquivo convencional ou uma tabela em um banco de dados.
Obs.: Incluir aqui o modelo de banco de dados.

### Restrições ao desenho
Restrições de projeto impostas por padrões externos, com influência da legislação, tipo
legislação fiscal municipal, estadual e federal.

### Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e sub características
recomendadas pela norma [ISO-9126](https://drive.google.com/open?id=14-
OfxrvT5pD4sblFt234r8NPBNwt2HmG) ou mais atual.

## Objetos/Classes
### Modelo Conceitual
Ou Classes de Análise, ou Modelo de Domínio. São sinônimos para: Classes, Associações,
nomes das associações, Multiplicidades e Atributos, mas sem métodos.

### DSS – Diagramas de Sequência do Sistema
Eventos e Operações de Casos de Uso, denotando as mensagens entre os objetos do domínio
para atender ao Caso de Uso).

### Contratos (das Operações do DSS)

### Classes de Implementação

Ou comumente denominado genericamente de Diagrama de Classes, com: Classes,
Associações, nomes das associações, Multiplicidades, Atributos e com Métodos. Atribuição de
responsabilidades com GRASP (General Responsibility Assignment Software Patterns) que são
um conjunto de princípios e diretrizes para atribuição de responsabilidades em projetos de
software orientados a objetos.

# Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points -
UCP.

# Referências

IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes
— Requirements engineering.

Obs.: Os itens deste modelo de especificação, recomendado pela IEEE, poderão ser
complementados com novos itens, caso sejam justificáveis.