# Introdução ao wiki

**Documentação oficial do Netzed, escrita por Matheus Quelucci, e apoiado pela comunidade**

***
## 2023.8.1.1

> * Desenvolvido em Agosto de 2023;
> * **Integrado ao _NMAP_;**
> * Interface terminal;

***

### Requisitos mínimos

1. **Windows 64bits (x86_64), com interface de rede ativa;**
2. [**Python**](https://www.python.org/downloads/)
3. [**Nmap**](https://nmap.org/download)

***

### Como devo instalar e usar?

Descompacte a pasta em um diretório de fácil acesso, pois os _exports_ ficam nela em subpastas de acordo com a varredura feita (Ping ou TCP/UDP)

Sugiro realizar o seguinte procedimento:

1. Descompacte a pasta na sua área de trabalho;
2. Crie um atalho do executável "Netzed.exe" que está nessa pasta na sua área de trabalho;

***

### Como funcionam as varreduras?

A varredura **TCP/UDP** escaneia as portas TCP/UDP de cada host ativo encontrado na rede, ou seja, verifica o estado delas, os quais podem ser:

* **Closed:** A porta está fechada e não responde a conexões.
* **Open:** A porta está aberta e responde a conexões.
* *.*Filtered:** A porta está bloqueada por um firewall ou filtro de pacotes, e o Nmap não conseguiu determinar se a porta está aberta ou fechada.
* **Unfiltered:** A porta não pôde ser determinada como aberta ou fechada, mas o Nmap sabe que ela não está filtrada.
* **Open|Filtered:**  O estado da porta não pode ser determinado com certeza, mas é possível que a porta esteja aberta ou filtrada.
* **Closed|Filtered:**  O estado da porta não pode ser determinado com certeza, mas é possível que a porta esteja fechada ou filtrada.
* **Unspecified:** O estado da porta não foi especificado ou não pôde ser determinado.

Após realizar a varredura, o Netzed tenta encontrar a pasta tcpudp_exports para exportar o resultado em um arquivo .csv. 
**Antes de exportar, é solicitado ao usuário se ele deseja exportar!**

A varredura **PING** apenas escaneia os hosts ativos na rede. O processo de exportação é o mesmo, porém feito na pasta **ping_exports**

***

### Endereços aceitos para varredura e metodologia de leitura

**São aceitos apenas endereços IPv4 e máscaras CIDR**

Um IPv4 válido é formado por 4 conjuntos numéricos conhecidos como **_octais_**, que variam entre 0 e 255 (0.0.0.0 até 255.255.255.255)

**Exemplos de endereços válidos:**

* 192.168.1.0/24
* 192.168.1.128/25
* 192.168.1.101/32

O mecanismo do Netzed funciona da seguinte forma: "Ao escanear uma rede, o Netzed separa os hosts ativos dos inativos através de uma pré-varredura PING, para poupar tempo, e depois faz a varredura de portas TCP/UDP nesses hosts ativos"

Caso queira analisar um host, insira o IPv4 dele e a máscara deve ser /32 ou deve estar vazia. 

**Se esse host estiver isolado da sua rede, seja numa outra subrede, seja numa VLAN, a varredura falhará (ou não o encontrará).**

Caso defina uma máscara de uma subrede, mas a estação que possui o Netzed não está nessa subrede e nem tem acesso, a varredura falhará.

***

### Possíveis erros e como proceder

1. **Erro na varredura TCP/UDP ou PING**
   1. Interface de rede desconectada;
   2. Rede alvo fora do alcance (subrede inacessível/problema nos dispositivos de interconexão);
   3. Firewall de rede;
2. **Exportação impossibilitada! A pasta não existe ou não está acessível no diretório**
   1. Tente verificar se você possui acesso a essa pasta e se tem permissão de leitura e escrita;
   2. Verifique o caminho do atalho (ele deve apontar para o diretório que contém essas pastas!);
   3. Se as pastas não existirem, basta criar elas no mesmo diretório do executável (netzed.exe);
3.** "Executando varredura" travado**
   1. Provavelmente a máscara de rede/subrede está incorreta, ou a rede/host alvo estão inacessíveis, mas o NMAP ficará tentando varrer até ser interrompido. Use Ctrl + C para interromper o Netzed e inicie novamente;
4. **Exportação vazia**
   1. Provavelmente algum parâmetro (endereço IP, máscara, portas TCP/UDP) não foram inseridos corretamente;
   2. Firewall de rede;
   3. Não há nenhum host ativo na rede alvo, ou o host alvo está desligado;

***





