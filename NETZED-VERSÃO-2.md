# Introdução

**Documentação oficial da _versão 2023.11.2.2_ do _NETZED_**

## Funcionalidades

1. Integração com _NMAP_;
2. Interface _GRÁFICA_;
3. Validação de endereço IP e máscara de rede (notação _CIDR_);
4. Validação de portas TCP e UDP para varredura;
5. Validação de caminho de exportação;
6. Personalização das portas TCP/UDP e dos caminhos de exportação;
7. Personalização do _timeout_ e da **intensidade** da varredura;
8. **Buffer único para varreduras**, possibilitando exportação posterior;

## Primeiros passos

### Configurando e preparando o ambiente

1. Certifique-se que a máquina possui o [Python 3](https://www.python.org/downloads/) e o [NMAP](https://nmap.org/download.html) instalados;
2. Ao baixar o pacote compactado do NETZED versão 2, você deve descompactá-lo em um diretório de fácil acesso;
3. Abra a pasta descompactada e crie um atalho do executável _netzed.exe_ na sua área de trabalho;
4. Inicialmente, os diretórios de exportação estão como "_NO PATH DEFINED_". Portanto, vamos defini-los:
   1. Clique em "PESQUISAR", ao lado da caixa de texto para o TCP/UDP;
   2. Uma janela de seleção de pasta será aberta. Selecione a pasta que você deseja que o NETZED exporte as varreduras TCP/UDP;
   3. Repita o processo para PING;

### Realizando uma varredura TCP/UDP

1. No painel de "Endereçamento", insira o endereço IP do _host_/_rede_ que você deseja escanear;
2. Há duas opções referentes ao **Destino do endereço IP**: "Rede" e "Host";
   1. Caso seja uma "Rede", insira a máscara de rede no campo "Máscara de rede" utilizando a _notação CIDR_;
   2. Caso seja um "Host", a máscara será definida para "/32" e o campo será bloqueado. Não se preocupe, ao clicar em "Rede" ele é desbloqueado novamente;
3. No painel de "Portas TCP/UDP", você pode personalizar as portas que você deseja escanear ou usar as portas padrão do NETZED;
4. Para realizar a varredura, clique em "VARREDURA TCP/UDP";
5. Um **terminal** do _NMAP_ será aberto. **NÃO FECHE ELE!**;
6. No final, caso dê tudo certo, um _pop-up_ vai perguntar se você deseja exportar imediatamente ou não. Caso clique em "No", os dados serão armazenados em _buffer_ para exportar posteriormente;

**AVISO: O BUFFER SÓ ARMAZENA UMA VARREDURA! CASO FAÇA OUTRA, O BUFFER SERÁ SOBRESCRITO!**

### Realizando uma varredura PING

1. No painel de "Endereçamento", insira o endereço IP do _host_/_rede_ que você deseja escanear;
2. Há duas opções referentes ao **Destino do endereço IP**: "Rede" e "Host";
   1. Caso seja uma "Rede", insira a máscara de rede no campo "Máscara de rede" utilizando a _notação CIDR_;
   2. Caso seja um "Host", a máscara será definida para "/32" e o campo será bloqueado. Não se preocupe, ao clicar em "Rede" ele é desbloqueado novamente;
3. Para realizar a varredura, clique em "VARREDURA PING";
4. Um **terminal** do _NMAP_ será aberto. **NÃO FECHE ELE!**;
5. No final, caso dê tudo certo, um _pop-up_ vai perguntar se você deseja exportar imediatamente ou não. Caso clique em "No", os dados serão armazenados em _buffer_ para exportar posteriormente;

### Exportando uma varredura (Exportação Posterior)

Caso já tenha feito uma varredura e ela tenha sido bem sucedida, mas por algum motivo você não conseguiu ou optou por não exportá-la imediatamente após o término da varredura

1. Clique em "Exportar a última varredura";
2. O NETZED irá exportar os dados da varredura mostrada no painel "Resumo";
3. Caso dê algum erro na exportação, fique TRANQUILO. O sistema **preserva** os dados da varredura até outra ser feita ou o sistema ser fechado;