# Monitoramento de Rede com Zabbix e SNMP

## Sobre o Projeto
Ambiente de monitoramento de redes configurado com **Zabbix** para acompanhar a disponibilidade e o desempenho de dois hosts interligados via **Tailscale**:
- **Servidor Linux (`nms01.exemplo.com`):** monitorado via **SNMPv3** (`authPriv` com SHA1/AES128), **ICMP Ping** e cenário web (**Nginx HTTP 200**) com alerta de queda.
- **Estação Windows (`ws01.exemplo.com`):** monitorada via **SNMPv2c** e **ICMP Ping**.

## Infraestrutura Docker
O servidor de monitoramento roda em containers gerenciados pelo **Docker Compose**, isolando os componentes da stack do Zabbix (**Zabbix Server**, **banco de dados** e **interface web**), com rede interna, volumes persistentes e exposição da interface web na porta `8080`.

## Arquivos do Repositório

| Arquivo | O que é |
| :--- | :--- |
| `docker-compose.yml` | Arquivo de orquestração do Docker Compose que define e sobe os containers da stack do Zabbix, incluindo redes, portas, volumes e variáveis de ambiente. |
| `snmpd.conf` | Arquivo de configuração do serviço agente SNMP (`snmpd`) no servidor Linux, responsável por definir a porta de escuta (`UDP 161`), dados de inventário e o controle de acesso via SNMPv3. |
