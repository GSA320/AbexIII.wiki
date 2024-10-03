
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


# Titulo: "Projeto Peregrino"
# Equipe (engenheiro e desenvolvedores):	
Murylo Augusto Teixeira, Diogo Felipe Alves Brugnerotto, Gustavo S. Alves, Marco Stanick, Erik Knoblauch Rickwardt.

 
Chapecó/SC - 14.04.2024 
</tbody> 

<footer>
<p>Introdução
Projeto de software para a disciplina de ABEX III e ABEX IV
</p>
</footer>

# 1. Introdução

### 1.1 Resumo do Projeto: 
#### 1.1.1 Descrição textual
O Projeto Peregrino é uma aplicativo para celulares que tem como objetivo auxiliar motoristas de aplicativo, com funções para ajudar o motorista em sua rotina.
#### 1.1.2 Características gerais do projeto "Peregrino"
O projeto Peregrino visa reunir várias funções, relatórios e ferramentas para os motoristas de aplicativos, visando facilitação no cotidiano do profissional.

### 1.2 Plataforma de desenvolvimento
O Projeto será desenvolvido em Java, usando programação Orientada em objetos.

O Hardware necessário para desenvolver: 
> Um Computador com 16gb a 32 GB de RAM, sistema operacional Windows 11 e com acesso a internet.

IDE
> AndroidStudio. O Android Studio é projetado especificamente para o desenvolvimento de aplicativos Android. Ele fornece um conjunto abrangente de ferramentas e recursos que facilitam a criação, a depuração e o teste de aplicativos para a plataforma Android.

### 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
O aplicativo será disponível em Qualquer dispositivo Android com o sistema operacional Android 7 ou superior com acesso a internet.

Nota: Os requerimentos de hardware podem mudar conforme o desenvolvimento do projeto.

### 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
CARTEIRA:
 - A carteira do usuário do motorista é todo o extrato financeiro final resultado de todas configurações pré definidas e procedimentos executados pelo usuário.

### 1.5 Perspectiva do produto
#### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Front-end Móvel: O aplicativo estará exclusivamente disponível para dispositivos móveis, uma vez que, no contexto de um veículo, o smartphone representa uma opção mais viável, já que o motorista vai poder usar como sobreposição ou já vai estar usando outro aplicativo.

O design da interface deve ser intuitivo e de fácil utilização, uma vez que a essência do projeto reside em simplificar a rotina do usuário.
Isto se torna mais fundamental devido a analise de criticas realizadas pelo SR. Marco Stanick, como explanado nas analises e feedback coletado, quando o usuário não consegue encontrar uma função nas telas iniciais ou precisa procurar pela mesma, acaba perdendo o interesse na aplicação.

### 1.6 Restrições (Lei Geral de proteção de dados, etc...)
O aplicativo necessita de permissão do usuário para acessar localização, microfone, chamadas e sobreposição de tela.

# 2. Requisitos funcionais

### 2.1 Calculo da viabilidade
Um calculo que aplica a fórmula (pegar a distancia do motorista até o passageiro juntamente com o gasto médio do veículo) em cima da localização + destino(com sobreposição de tela) + gasto do veiculo(API ou banco de dados)

### 2.2 Ajuda em emergência
É uma função que irá ajude o cliente caso algum acidente ocorra, se o carro apresentar alguma falha no meio do trajeto, o cliente pode buscar nessa função pela mecânica mais próxima, por exemplo.

### 2.3 Geração de relatório
Cria um relatório específico que o cliente requisita (relatório de dado de rota, tempo de corrida...)

### 2.4 Opção de Áreas

#### 2.4.1 Área de perigo
É uma função que visa mostrar possíveis rotas alternativas, para a segurança tanto do motorista quanto do passageiro (Possivelmente será alocado como servidor onde diversos usuários podem adicionar marcadores e demais flags em um mapa coletivo).

#### 2.4.2 Área de lucro
Armazena o histórico das regiões que o motorista mais teve lucro em um determinado período.

### 2.5 Talkchat de IA  por voz (REQUER VALIDAÇÃO DE MVP)
É uma implementação que visa uma IA que compreende voz, para o cliente utilizar as funções do aplicativo sem precisar usar as mãos e fazer pausas durante o trajeto.

### 2.6 Sistema de rodízio
Funcionalidade que permite o rodízio correto dos pneus caso o motorista decida utilizar essa opcão.

# 3. Requisitos não funcionais
Aqui serão listados em texto todos os requisitos não funcionais.

### 3.1 Desenvolvido em JAVA
O aplicativo deve ser desenvolvido em Java pela eficiência e alta compatibilidade da linguagem.

### 3.2 Programação OO (Orientada a objetos)
A POO deve ser usada para o melhor compreendimento do código, pois o desenvolvedor precisa estruturar seu código de forma que cada elemento possua seus atributos e responsabilidades.

### 3.3 Banco de dados servidor postgreSQL
é uma ótima opção para aplicações que exigem escalabilidade e um alto nível de disponibilidade que necessitam processa um conjunto de dados muito rapidamente.

### 3.4 Desenvolvimento IDE AndroidStudio
Foi o IDE escolhido pois o foco do aplicativo serão sistemas Android.

### 3.5 Acesso à localização
o aplicativo deve ter acesso à localização do usuário para poder utilizar o GPS.

### 3.6 Utilização de inteligência artificial
A I.A é utilizada para executar comandos de voz dentro do aplicativo acessando funções sem que o motorista precise tirar as mãos do volante.

### 3.7 API de veículos
A API serve para automatizar a escolha do modelo de veiculo utilizado pelo usuário, assim facilitando os cálculos de consumo de combustível.

### 3.8 Compatibilidade Android 7 ou superior
O aplicativo só funciona em sistemas Android 7 ou superior.

### 3.9 Duas versões do aplicativo
O aplicativo contém uma versão standard e uma paga com benefícios e funções adicionais.

# 4. Artefatos

### 4.1 Análise de UCP
[EXERCÍCIO  - Estimativa de Valor do Projeto Com Use Case Points (1) (1).xlsx](https://github.com/arrosdose/ABEXII/files/13678879/EXERCICIO.-.Estimativa.de.Valor.do.Projeto.Com.Use.Case.Points.1.1.xlsx)
### 4.2 Diagrama de classes
![Diagrama de Classes final (2)](https://github.com/user-attachments/assets/dfdb4544-8a84-450f-9766-913a65edf581)
### 4.2 Diagrama de casos de uso
![Diagrama de Casos final (1)](https://github.com/user-attachments/assets/f11c308d-bc1a-4bca-9172-e27f075342e3)
### 4.3 Diagrama BPMN
![BPM](https://github.com/user-attachments/assets/7b52436f-83bc-4a80-babb-b036abf96ffd)
### 4.4 Diagrama de sequência
![Diagrama de sequenciaIMG drawio](https://github.com/user-attachments/assets/1bc2d84b-fe71-4177-8c04-e67a97650463)
### 4.5 Modelo conceitual
![image](https://github.com/user-attachments/ABEXII/assets/147007827/f649fc34-b29f-475c-8a94-4696e72abbd8)
### 4.6 Mockup do Aplicativo:
![image](https://github.com/user-attachments/ABEXII/assets/148504064/412bb1e9-d72d-482c-a16e-6bea80deb0ef)
### 4.7 Wireframe do Aplicativo:
![image](https://github.com/user-attachments/ABEXII/assets/148504064/53a8841e-73df-4fc1-b8da-359051c1c4c1)