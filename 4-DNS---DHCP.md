### DNS - It seems you'd like to add a DNS entry or discuss DNS in your network. DNS (Domain Name System) is responsible for translating domain names into IP addresses, allowing users to access websites and other resources using easy-to-remember names instead of numeric IP addresses.
* O funcionamento do DNS (Domain Name System) é essencialmente uma forma de tradução de nomes de domínio em endereços IP. Aqui está uma visão geral simplificada de como o processo funciona:

* Solicitação de Resolução DNS: Quando você digita um nome de domínio (por exemplo, "google.com") em seu navegador da web ou qualquer outro aplicativo que precise de acesso à internet, o sistema operacional envia uma solicitação de resolução DNS para um servidor DNS.

* Consulta ao Servidor DNS: O servidor DNS recebe a solicitação e verifica se tem o registro de resolução correspondente para o nome de domínio solicitado em seu banco de dados. Se o registro estiver presente e atualizado, ele retornará imediatamente o endereço IP associado ao nome de domínio.

* Caching e Recursão: Se o servidor DNS não tiver o registro em seu cache ou banco de dados local, ele pode encaminhar a consulta para outros servidores DNS até encontrar a informação necessária. Esse processo é conhecido como recursão.

* Resposta ao Cliente: Uma vez que o servidor DNS encontre o registro de resolução, ele retorna o endereço IP associado ao nome de domínio para o sistema operacional do cliente.

* Armazenamento em Cache: O sistema operacional do cliente geralmente armazena temporariamente a resposta em seu cache local para acesso mais rápido em consultas futuras.

* Acesso ao Recurso: Com o endereço IP agora conhecido, o sistema operacional pode enviar solicitações de rede para o servidor associado ao domínio solicitado, permitindo o acesso ao recurso desejado.

### DHCP
(Dynamic Host Configuration Protocol) é um protocolo de rede utilizado para atribuir automaticamente endereços IP e outras configurações de rede para dispositivos em uma rede local. Aqui está um resumo do funcionamento básico do DHCP:

    Solicitação de Endereço IP: Quando um dispositivo se conecta a uma rede local, ele pode enviar uma solicitação de endereço IP por meio de DHCP. Essa solicitação é enviada por meio de um pacote de broadcast, o que significa que é enviado para todos os dispositivos na rede local.

    Servidor DHCP Responde: O servidor DHCP, que geralmente está configurado no roteador ou em um servidor dedicado, recebe a solicitação do dispositivo. Ele então seleciona um endereço IP disponível em seu pool de endereços e envia uma resposta ao dispositivo que fez a solicitação.

    Atribuição do Endereço IP: O dispositivo que solicitou o endereço IP recebe a resposta do servidor DHCP, que inclui o endereço IP atribuído, bem como outras informações de configuração de rede, como o endereço do gateway padrão, o servidor DNS e o tempo de locação do endereço IP.

    Renovação do Aluguel: O endereço IP atribuído tem um tempo de locação associado a ele. Antes que esse tempo expire, o dispositivo pode renovar o aluguel do endereço IP enviando uma solicitação de renovação para o servidor DHCP. Se o servidor DHCP ainda estiver disponível e o endereço IP ainda estiver disponível, o servidor responderá com uma renovação do aluguel.

    Liberação do Aluguel: Quando um dispositivo desconecta da rede ou não precisa mais do endereço IP, ele pode liberar o aluguel do endereço IP enviando uma solicitação de liberação para o servidor DHCP. Isso permite que o servidor DHCP recicle o endereço IP e o torne disponível para outros dispositivos na rede. 

