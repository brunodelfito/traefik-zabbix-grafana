# Monitoramento do Traefik com Zabbix + Grafana via Métricas Prometheus

<p align="center">
  <img src="https://img.shields.io/badge/Traefik-v2%20%26%20v3-blue?style=for-the-badge&logo=traefikproxy" />
  <img src="https://img.shields.io/badge/Zabbix-6.x%20%26%207.x-purple?style=for-the-badge&logo=zabbix" />
  <img src="https://img.shields.io/badge/Grafana-Ready-orange?style=for-the-badge&logo=grafana" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

## 🧩 Introdução:

Saber identificar o volume de trafego que passa atravez do Traefik. Este projeto oferece uma solução completa e prática para monitorar o Traefik com o Zabbix utilizando métricas no formato Prometheus, com suporte visual por meio de um dashboard Grafana.

Imagine poder visualizar instantaneamente, em um único dashboard, métricas vitais como a quantidade de requisições por segundo para cada serviço, a distribuição de latência (quantos requests levam <1s e <5s), e a taxa de sucesso e erro por método HTTP (GET, POST, etc.). Ter essa visibilidade não é um luxo, é fundamental para identificar gargalos, otimizar o desempenho e garantir uma experiência de usuário de alta qualidade.

O template Zabbix desenvolvido permite a coleta automática e estruturada de métricas como:
* Quantidade de requisições HTTP por segundo
* Tempo de resposta agrupado por faixas (ex.: requisições finalizadas em até 1s, 5s)
* Quantidade de requisições por método (GET, POST, PUT, etc.)
* Código de resposta HTTP (200, 404, etc.)

Essas informações são visualizadas de forma intuitiva em um painel Grafana já pronto, facilitando a análise de performance e comportamento de aplicações expostas por meio do Traefik.

Unimos o poder do Traefik, a robustez na coleta de dados do Zabbix e a excelência em visualização do Grafana.


## 📊 Dashboard de Exemplo

Prévia do que você pode esperar do dashboard do Grafana.

![Dashboard Grafana para Traefik](img/grafana-dashboard.png)


## 🌏 O Que Este Repositório Oferece?

* **`docker-compose.yml`**: Um arquivo de configuração do Docker Compose com um serviço Traefik já preparado para expor as métricas no formato Prometheus.
* **Template Zabbix (`template-traefik-prometheus.xml`)**: Um template completo para Zabbix (v6.x/v7.x) com Regras de Descoberta (LLD) para monitorar:
    * Requisições e latências por Serviço (Service).
* **Dashboard Grafana (`dashboard-grafana.json`)**: Um painel pré-configurado para o Grafana que se conecta à fonte de dados do Zabbix e exibe as métricas de forma organizada e visual.
    * O [Plugin Zabbix para Grafana](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/) instalado no seu Grafana.





## 🚀 Guia de Configuração

#### Passo 1: Configurar e Iniciar o Traefik

1.  **Configurar Trafik no Docker:**
    * O arquivo `docker-compose.yml` está parametrizado para o Traefik exportar as metricas no formato Prometheus.

#### Passo 2: Configurar o Zabbix

1.  **Importe o Template:**
    * No Zabbix, vá para `Data collection` -> `Templates` e clique em `Import`.
    * Selecione o arquivo `Template-Zabbix-Trafik-Zabbix(Metrics-Prometheus).xml` deste repositório e importe-o.
2.  **Crie o Host:**
    * Vá para `Data collection` -> `Hosts` e crie um novo host para representar seu serviço Traefik.
    * Utilize o template "Traefik-Prometheus-Metrics" a este novo host.
3.  **Configure a Macro Essencial:**
    * Na aba `Macros` do host que você acabou de criar, você encontrará a macro `{$URL_TRAEFIK_PROMETHEUS_METRICS}`.
    * **⚠️ Este passo é crucial!** Você deve preencher o valor desta macro com a URL onde as métricas do seu Traefik estão expostas.
    * **Exemplo:** `http://traefil.local/metrics`

Após alguns minutos, o Zabbix começará a executar as regras de descoberta e os itens começarão a ser populados com dados.


#### Passo 3: Configurar o Grafana

1.  **Conecte à Fonte de Dados Zabbix:** Certifique-se de que seu Grafana está conectado à API do seu Zabbix.
2.  **Importe o Dashboard:**
    * No Grafana, vá para a seção `Dashboards`.
    * Clique em `Import` e faça o upload do arquivo `Template-Grafana-Trafik-Zabbix (Metrics-Prometheus).json`.
    * Durante a importação, o Grafana pedirá para você selecionar a fonte de dados Zabbix. Selecione a correta.
3.  **Visualize!** Seu dashboard começará a exibir as métricas do Traefik coletadas pelo Zabbix.