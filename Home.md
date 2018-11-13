Bem-vindo a wiki Controle-Maracatronics!

# Introdução
A Maracatronics é uma equipe de robótica da Universidade Federal de Pernambuco que compete em competições de ensino superior em diversas categorias. Este projeto é o desenvolvimento do software de um time de robôs para jogar na SSL-F180.
# Requerimentos
Softwares e Hardwares necessários para a execução do projeto
### Placa Tiva
Esta placa é utilizada como o hardware principal do robô. Nela estará conectado o receptor de dados vindos do computador que estará executando as estratégias. Além disto, outra placa do mesmo modelo é conectado ao computaodor e funciona como transmissor dos dados de estratégia.
* [Datasheet](http://www.ti.com/lit/ds/symlink/tm4c123gh6pm.pdf)
* [Referências](https://www.arduino.cc/reference/en/)
### Rádio ENRF24
Este rádio é utilizado como o transmissor e recptor de dados entre o robô e o PC com a estratégia.
* [Datasheet](https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf)
### Energia
Este é um software basado na interface e linguagem do software do Arduino. Ele serve para a programação, compilação e transmissão dos códigos para a placa Tiva. Para a execução e transmissão dos códigos através deste software, é necessária a instalação do Drive Stallaris e da Biblioteca do ENRF4.
* [Download](http://energia.nu/download/)
* [Drive Stellaris](https://github.com/GabrielSMarques/Controle-Maracatronics/tree/master/SSL-F180/Enegia/Drivers)
* [Bibliotecas](https://github.com/GabrielSMarques/Controle-Maracatronics/tree/master/SSL-F180/Enegia/Libraries)
### Processing
Esta API Java é mais utilizada para o desenvolvimento de programas que ajudem na execução de testes, pois pode fazer a comunicaçõ do PC com a Tiva através da USB facilmente.
* [Download](https://processing.org/download/)
* [Referências](https://processing.org/reference/)
### SSL-Vision
Este é o software disponibilizado pela SSL-F180 que irá pegar os dados das câmeras do jogo, executar algortimos de visão computacional e assim enviar os resultados aos PCs das equipes competidoras.
* [Documentação](https://github.com/RoboCup-SSL/ssl-vision/wiki)
