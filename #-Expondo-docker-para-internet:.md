  Se deseja criar seu servidor em uma máquina local linux utilizando docker, e expor suas portas para acesso externo, siga os passos abaixo:

  Antes, vamos entender algumas conceitos:
  - DMZ: é uma sigla para Demilitarized Zone (Zona Desmilitarizada)
  - Port forwarding (Redirecionamento de portas): direcionar uma porta da rede de um nó de rede para outro. Esta técnica pode permitir que um usuário alcance uma porta em um endereço de IP privado mesmo estando fora dessa rede.

  Para começar, vamos rodar o comando no terminal:
  ```shell
  ifconfig
  ```

  Em seguida iremos pegar o Ipv4 que possuí gatewa, geralmente da placa de rede ou da placa de wifi (wlp2s0)
  ````shell 
  eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
          inet 172.168.0.15  netmask 255.255.200.0  broadcast 172.168.0.15
          inet6 fe81::215:5dgg:fa18:e54f  prefixlen 64  scopeid 0x20<link>
          ether 00:15:5d:18:f5:4e  txqueuelen 1000  (Ethernet)
  ````

  Entrar nas configurações do moldem acessando http://192.168.0.1 ou http://192.168.1.1
  Ir em configurações avançadas > DMZ host > colocar o ipv4 obtido anteriormente e aplicar ajustes

  Em seguida abrir as portas desejadas em Avançado -> encaminhamento de porta
    - Adicionar as portas desejas e marcar o protocolo TPC/UDP

  Para testar se as portas estão abertas acessar passando a porta desejada (geralmente é necessário iniciar o serviço/aplicação referente a porta)
  - https://portchecker.co