# Zabbix Template: Veeam Backup & Replication via REST API

Este é um template Zabbix de alto desempenho projetado para monitorar a infraestrutura do **Veeam Backup & Replication** utilizando a sua REST API nativa (port 9419). 

Este template foi construído e otimizado para funcionar **exclusivamente com a versão `v1.3-rev0` da API**, garantindo a coleta de métricas de espaço e status de forma estável e precisa para ambientes rodando o Veeam v13.

## Funcionalidades (Low-Level Discovery - LLD)

O template utiliza descoberta automática para mapear e monitorar três pilares principais do Veeam:

* **Repositórios:** Capacidade total, espaço livre, espaço utilizado (em GB e %) e status de conexão (Online/Offline).
* **Jobs de Backup:** Status da última execução (Success, Warning, Failed), duração, contagem de objetos, progresso atual (%), status em tempo real e datas de próxima/última execução.
* **Proxies:** Status de disponibilidade (Online/Offline) e estado de configuração (Enabled/Disabled).

## Pré-requisitos

* **Zabbix Server:** Versão 6.2 ou superior (devido à estrutura YAML e uso nativo do Item Type SCRIPT / JavaScript).
* **Veeam Data Platform:** Exclusivo para **Versão 13** com o serviço REST API habilitado.
* **Rede:** O Zabbix Server/Proxy deve ter acesso à porta `9419` do servidor Veeam.
* **Credenciais:** Um usuário no Veeam com permissões de leitura (Viewer) via API.

## Instalação e Configuração

1.  Faça o download do arquivo `zabbix_export.yaml`.
2.  No painel do Zabbix, navegue até **Data collection** &gt; **Templates** e clique em **Import**.
3.  Selecione o arquivo baixado e confirme a importação.
4.  Vincule o template `Veeam Backup and Replication by HTTP - ADAPTABLE- VERSION` ao host que representa o seu servidor Veeam.
5.  Configure as **Macros** do host conforme a tabela abaixo.

## Macros Necessárias

Para que os scripts JavaScript consigam autenticar e extrair os dados, configure as seguintes macros no seu Host:

| Macro | Valor Padrão | Descrição |
| :--- | :--- | :--- |
| `{$VEEAM.API.URL}` | `https://:9419`https://:9419`</a> | URL base da API do Veeam (inclua `https://`https://`</a> e a porta). |
| `{$VEEAM.API.VERSION}` | `v1.3-rev0` | Versão da API a ser utilizada (Obrigatório o uso exato de `v1.3-rev0`). |
| `{$VEEAM.USER}` | `&lt;user_api&gt;` | Usuário com permissão de leitura no Veeam. |
| `{$VEEAM.PASSWORD}` | `&lt;senha_api&gt;` | Senha do usuário. |
| `{$REPO.HIGH}` | `90` | Porcentagem (0-100) para acionar o alerta de repositório cheio. |
| `{$CREATED.AFTER}` | `7` | *(Opcional)* Parâmetro auxiliar de consulta. |

## Triggers e Alertas Inclusos

Este template foi projetado para gerar alertas críticos proativamente:

* **Jobs:** Alerta de prioridade `High` caso a última execução do Job resulte em falha (`Failed`).
* **Repositórios:** Alerta de prioridade `High` se o repositório ficar `Offline` ou se o espaço utilizado ultrapassar o limite definido em `{$REPO.HIGH}` (Padrão: 90%).
* **Proxies:** Alerta de prioridade `High` se o Proxy ficar `Offline` ou for `Desabilitado` intencionalmente.

## Contribuição

Contribuições, issues e pull requests são sempre bem-vindos! Se você encontrar algum bug ou melhoria para essa versão específica da API, sinta-se à vontade para abrir uma issue.
<br>
