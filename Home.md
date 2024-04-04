
<tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td>
             <img
          src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
             width="70"
             height="85" />
            </td>
        </tr>
        <tr>
  

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


# Titulo: "Projeto Copiloto"
# Equipe (engenheiro e desenvolvedores):	
Igor Zanatta Palliga, Murylo Augusto Teixeira, Diogo Felipe Alves Brugnerotto, Gabriel Bregalda, Gustavo Alves.

 
Chapecó/SC - 19.10.2023 
</tbody> 

<footer>
<p>Introdução
Projeto de software ABEXII
</p>
</footer>

# 1. Introdução

# 1.1 Resumo do Projeto: 
### 1.1.1 Descrição textual
O Projeto Copiloto é uma aplicativo para celulares que tem como objetivo auxiliar motoristas de aplicativo, com funções para ajudar o motorista em sua rotina.
### 1.1.2 Características gerais do "Projeto Copiloto"
O projeto copiloto visa reunir várias funções que, anteriormente o usuário necessitária ter vários aplicativos diferentes para alcançar o mesmo resultado, em um só aplicativo, otimizando manuseio dessas funções para o usuário.

# 1.2 Plataforma de desenvolvimento
O Projeto será desenvolvido em Java, usando programação Orientada em objetos.

O Hardware necessário para desenvolver: 
> Um Computador com 16gb a 32 GB de RAM, sistema operacional Windows 10 e com acesso a internet.

IDE
> AndroidStudio. O Android Studio é projetado especificamente para o desenvolvimento de aplicativos Android. Ele fornece um conjunto abrangente de ferramentas e recursos que facilitam a criação, a depuração e o teste de aplicativos para a plataforma Android.

# 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
O aplicativo será disponível em Qualquer dispositivo Android com o sistema operacional Android 7 ou superior com acesso a internet.

Nota: Os requerimentos de hardware podem mudar conforme o desenvolvimento do projeto.

# 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
Nenhuma sigla exclusiva do aplicativo atualmente.

# 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Front-end Móvel: O aplicativo estará exclusivamente disponível para dispositivos móveis, uma vez que, no contexto de um veículo, o smartphone representa a única opção viável.

O design da interface deve ser intuitivo e de fácil utilização, uma vez que a essência do projeto reside em simplificar a rotina do usuário.



# 1.6 Restrições (Lei Geral de proteção de dados, etc...)
O aplicativo necessita de permissão do usuário para acessar a localização, o microfone, chamadas e a sobreposição de tela.



# 2. Requisitos funcionais
Aqui é onde serão listados em texto todos os requisitos funcionais.

### 2.1.1 Cadastro
O cadastro consistira em pedir ao cliente um email e senha para cadastro. Depois de preencher os espaços, o cliente receberá um email de confirmação. O cadastro também irá requisitar a placa e o modelo do carro do cliente.
### 2.1.2 Login
É necessário usar o email e senha pedidos anteriormente para logar na conta.
### 2.1.3 Calculo da viabilidade
Um calculo que aplica a fórmula (pegar a distancia do motorista até o passageiro juntamente com o gasto médio do veículo) em cima da localização + destino(com sobreposição de tela) + gasto do veiculo(API ou banco de dados)
### 2.1.4 Editar cadastro
Nesta função, o cliente terá a opção de alterar o modelo e a placa do carro, assim como também poderá modificar o e-mail e a senha.
### 2.1.5 Ajuda em emergencia
É uma função que irá ajude o cliente caso algum acidente ocorra, se o carro apresentar alguma falha no meio do trajeto, o cliente pode buscar nessa função pela mecânica mais próxima, por exemplo.
### 2.1.6 Geração de relatório
Cria um relatório específico que o cliente requisita (relatório de dado de rota, tempo de corrida...)
### 2.1.7 efetivação de outros meios de pagamento
Incluir meios de pagamento alternativos para as corridas do cliente. (pix, crédito, débito e bancos digitais)
### 2.1.8 Parcelamento e flexibilidade de pagamento.
Semelhante ao sub tópico anterior, é um requisito que visa mais opções de pagamento para as corridas.
### 2.1.9 Opção de Áreas
#### 2.1.9.1 Área de perigo
É uma função que visa mostrar possíveis rotas alternativas, para a segurança tanto do motorista quanto do passageiro.
#### 2.1.9.1 Área de lucro
Armazena o histórico das regiões que o motorista mais teve lucro em um determinado período.
### 2.1.10 Talkchat de IA  por voz
É uma implementação que visa uma IA que compreende voz, para o cliente utilizar as funções do aplicativo sem precisar usar as mãos e fazer pausas durante o trajeto.

# 2.2 Requisitos não funcionais
Aqui serão listados em texto todos os requisitos não funcionais.

### 2.2.1 Desenvolvido em JAVA
O aplicativo deve ser desenvolvido em Java pela eficiência e alta compatibilidade da linguagem.
### 2.2.2 Programação OO (Orientada a objetos
A POO deve ser usada para o melhor compreendimento do código, pois o desenvolvedor precisa estruturar seu código de forma que cada elemento possua seus atributos e responsabilidades.
### 2.2.3 Banco de dados servidor postgreSQL
é uma ótima opção para aplicações que exigem escalabilidade e um alto nível de disponibilidade que necessitam processa um conjunto de dados muito rapidamente.
### 2.2.4 Desenvolvimento IDE AndroidStudio
Foi o IDE escolhido pois o foco do aplicativo serão sistemas Android.
### 2.2.5 Acesso à localização
o aplicativo deve ter acesso à localização do usuário para poder utilizar o GPS.
### 2.2.6 Utilização de inteligência artificial
A I.A é utilizada para executar comandos de voz dentro do aplicativo acessando funções sem que o motorista precise tirar as mãos do volante.
### 2.2.7 API de veículos
A API serve para automatizar a escolha do modelo de veiculo utilizado pelo usuário, assim facilitando os cálculos de consumo de combustível.
### 2.2.8 Compatibilidade Android 7 ou superior
O aplicativo só funciona em sistemas Android 7 ou superior.
### 2.29. Duas versões do aplicativo
O aplicativo contém uma versão standard e uma paga com benefícios e funções adicionais.

# 3. Análise de UCP
[EXERCÍCIO  - Estimativa de Valor do Projeto Com Use Case Points (1) (1).xlsx](https://github.com/arrosdose/ABEXII/files/13678879/EXERCICIO.-.Estimativa.de.Valor.do.Projeto.Com.Use.Case.Points.1.1.xlsx)


# 4. Diagrama de casos de uso
![image](https://github.com/arrosdose/ABEXII/assets/142118183/cbae3872-9d3a-4a0d-a6b1-bc06964cdf60)
![image](https://github.com/arrosdose/ABEXII/assets/142118183/7aaec864-fb44-4fc1-a526-feac3a539435)

# 5. Diagrama BPMN
![image](https://github.com/arrosdose/ABEXII/assets/142118183/dcf4974e-18d7-418e-8d93-7ca416e8563d)
# 6. Modelo conceitual
![image](https://github.com/arrosdose/ABEXII/assets/147007827/f649fc34-b29f-475c-8a94-4696e72abbd8)

# 7. Mockup do Aplicativo:
![image](https://github.com/arrosdose/ABEXII/assets/148504064/412bb1e9-d72d-482c-a16e-6bea80deb0ef)
# 8. Wireframe do Aplicativo:
![image](https://github.com/arrosdose/ABEXII/assets/148504064/53a8841e-73df-4fc1-b8da-359051c1c4c1)


