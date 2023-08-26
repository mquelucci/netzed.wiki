# Introdução ao wiki

**Documentação oficial do Netzed, escrita por Matheus Quelucci, e apoiado pela comunidade**

***
## 2023.8.1.1

> * Desenvolvido em Agosto de 2023;
> * **Integrado ao _NMAP_;**
> * Interface terminal;

### Requisitos mínimos

1. **Windows 64bits (x86_64), com interface de rede ativa;**
2. [**Python**](https://www.python.org/downloads/)
3. [**Nmap**](https://nmap.org/download)

### Como devo instalar e usar?

Descompacte a pasta em um diretório de fácil acesso, pois os _exports_ ficam nela em subpastas de acordo com a varredura feita (Ping ou TCP/UDP)

Sugiro realizar o seguinte procedimento:

1. Descompacte a pasta na sua área de trabalho;
2. Crie um atalho do executável "Netzed.exe" que está nessa pasta na sua área de trabalho;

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

### Formatos de IP aceitos para varredura

Você pode inserir o IP de uma rede, subrede ou host. Caso você use o ip de um host, será necessário utilizar a máscara CIDR /32.

**Exemplos:**

* 192.168.1.0/24
* 192.168.1.128/25
* 192.168.1.101/32



