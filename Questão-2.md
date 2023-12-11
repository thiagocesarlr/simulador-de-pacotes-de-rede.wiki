## Enunciado - Questão 2

<p align="justify">Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede
está funcionando perfeitamente! A empresa cresceu tanto que agora tem FILIAIS! E
NOVAMENTE o proprietário quer contar com você para ampliar a rede!!!
A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para
você que quer uma nova rede no segundo prédio com novamente 25 computadores.
Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja,
você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer
os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com
roteadores sem fio.

a) Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.

b) Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).

c) Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.

d) Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).

e) Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.</p>

## Layout da rede

Primeiramente temos que definir o IP e o Default Gateway do Server.

IP: 10.10.0.50

Default Gateway: 10.10.0.10

DNS: 1.1.1.1

![dhcp2](https://github.com/thiagocesarlr/simulador-de-pacotes-de-rede/assets/153532738/fe621156-dbae-4ef3-af67-c7dafe685c52)

Após selecionar o campo "Services" e ir na parte "DHCP"

![dhcp3](https://github.com/thiagocesarlr/simulador-de-pacotes-de-rede/assets/153532738/030fa0d0-5039-4505-884f-ed2a4eb984d3)

Para as configurações Wifi, em relação as duas redes:

![Wifi1](https://github.com/thiagocesarlr/simulador-de-pacotes-de-rede/assets/153532738/dd2400d9-da40-455a-8496-120686d992b8)

E na segunda rede:

![Wifi2](https://github.com/thiagocesarlr/simulador-de-pacotes-de-rede/assets/153532738/eaa765ad-b0e0-42af-95ae-31578549966b)

Por fim, temos o seguinte layout:

![LayoutPredio2](https://github.com/thiagocesarlr/simulador-de-pacotes-de-rede/assets/153532738/6f87fb03-20a6-4ed7-a294-fb2fc4ac49a6)
