Para configuração abaixo ser bem sucedida é necessário a instalação dos seguintes pacotes:
- snmp , snmpd e snmp-mibs-downloader download-mibs

Editar o arquivo /etc/snmp/snmpd.conf adicionando na tag extend em EXTENDING THE AGENT o diretório do script bash no arquivo.

OID's para implementação de itens no zabbix:

Taxa de CPU - Docker: .1.3.6.1.4.1.8072.1.3.2.3.1.1.6.100.111.99.107.101.114

Taxa de Memória - Docker: .1.3.6.1.4.1.8072.1.3.2.3.1.2.9.100.111.99.107.101.114.109.101.109

obs: repetir oid's nas chaves dos items criados.

Após criar itens, você pode criar gráficos com os itens criados, para monitoramento docker.

Também é necessário criar triggers com condições de alerta, para o valor -10. Com grau de **ATENÇÃO** quando o docker container, não fornecer coleta de dados. 
***
 