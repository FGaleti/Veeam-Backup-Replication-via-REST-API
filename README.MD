# Zabbix Template: Veeam Backup & Replication via REST API

Este é um template Zabbix de alto desempenho projetado para monitorar a infraestrutura do **Veeam Backup & Replication** utilizando sua REST API nativa, disponível na porta `9419`.

Este template foi construído e otimizado para funcionar **exclusivamente com a versão `v1.3-rev0` da API**, garantindo a coleta de métricas de espaço e status de forma estável e precisa em ambientes que utilizam o Veeam v13.

## Funcionalidades

O template utiliza **Low-Level Discovery (LLD)** para descobrir e monitorar automaticamente três componentes principais do Veeam.

### Repositórios

- Capacidade total;
- Espaço livre;
- Espaço utilizado em GB;
- Espaço utilizado em percentual;
- Status de conexão, como `Online` ou `Offline`.

### Jobs de Backup

- Status da última execução, como `Success`, `Warning` ou `Failed`;
- Duração da execução;
- Quantidade de objetos;
- Progresso atual em percentual;
- Status da execução em tempo real;
- Data da última execução;
- Data da próxima execução.

### Proxies

- Status de disponibilidade, como `Online` ou `Offline`;
- Estado de configuração, como `Enabled` ou `Disabled`.

## Pré-requisitos

- **Zabbix Server:** versão 6.2 ou superior, devido à estrutura YAML e ao uso nativo do tipo de item `SCRIPT` com JavaScript.
- **Veeam Data Platform:** versão 13, com o serviço REST API habilitado.
- **Rede:** o Zabbix Server ou Zabbix Proxy deve possuir acesso à porta `9419` do servidor Veeam.
- **Credenciais:** um usuário no Veeam com permissões de leitura via API, utilizando o perfil `Viewer`.

## Instalação e configuração

1. Faça o download do arquivo `zabbix_export.yaml`.
2. No painel do Zabbix, navegue até **Data collection > Templates**.
3. Clique em **Import**.
4. Selecione o arquivo `zabbix_export.yaml`.
5. Confirme a importação.
6. Vincule o template `Veeam Backup and Replication by HTTP - ADAPTABLE- VERSION` ao host que representa o servidor Veeam.
7. Configure as macros no host conforme as orientações abaixo.

## Macros necessárias

### `{$VEEAM.API.URL}`

**Valor padrão:**

```text
https://<ip>:9419
