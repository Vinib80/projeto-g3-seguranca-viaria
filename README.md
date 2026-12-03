# Segurança Viária Recife

Módulo veicular IoT com ESP32 que alerta o motorista em áreas de risco de sinistros.

Projeto da disciplina de **Sistemas Embarcados** (CESAR School), Grupo 3.
Professores: Bella Nunes e Jymmy Barreto.

## Sumário

- [Descrição](#descrição)
- [Arquitetura](#arquitetura)
- [Requisitos](#requisitos)
- [Hardware e pinagem](#hardware-e-pinagem)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Comunicação](#comunicação)
- [Firmware](#firmware)
- [Testes](#testes)
- [Problemas comuns](#problemas-comuns)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Documentação](#documentação)
- [Integrantes](#integrantes)

## Descrição

O objetivo é desenvolver um sistema de alerta para motoristas em áreas de risco de sinistros.

O ESP32 recebe de uma API a lista de trechos de risco, compara com a posição e a velocidade do veículo e sinaliza o nível de alerta com LEDs e buzzer. Ao mesmo tempo, publica a telemetria via MQTT para um dashboard web, que também envia comandos ao módulo.

| Alerta | Condição | Sinalização no módulo |
|---|---|---|
| 🟢 Verde | Fora de qualquer trecho de risco ativo | LED verde |
| 🟡 Amarelo | Dentro do trecho, até a velocidade segura | LED amarelo e um bipe curto ao entrar |
| 🔴 Vermelho | Dentro do trecho, acima da velocidade segura | LED vermelho e bipes intermitentes |

Neste protótipo, a **velocidade é simulada por um potenciômetro** e a **posição é uma rota simulada por software**. Os trechos de risco são **dados de demonstração**.

## Arquitetura

```mermaid
flowchart LR
    API["API de trechos<br/>FastAPI :8000"]
    ESP["Módulo veicular<br/>ESP32 + FreeRTOS"]
    MQTT["Broker Mosquitto<br/>:1883 e :9001"]
    DASH["Dashboard web<br/>HTML + JavaScript"]

    API -- "HTTP: trechos de risco" --> ESP
    API -- "HTTP: trechos de risco" --> DASH
    ESP -- "MQTT: telemetria e status" --> MQTT
    MQTT -- "WebSocket: telemetria e status" --> DASH
    DASH -- "WebSocket: comandos" --> MQTT
    MQTT -- "MQTT: comandos" --> ESP
```

A infraestrutura é local: o broker e a API rodam em um PC, em contêineres Docker, na mesma rede Wi-Fi do ESP32.

## Requisitos

### Funcionais

1. Obter da API a lista de trechos de risco (posição, raio, horários e velocidade segura).
2. Identificar se o veículo está dentro de um trecho ativo.
3. Sinalizar o alerta com LEDs e buzzer.
4. Publicar a telemetria via MQTT a cada 1 segundo.
5. Informar se o módulo está online ou offline.
6. Exibir no dashboard, em tempo real, alerta, velocidade, trecho, posição no mapa e gráfico dos últimos 2 minutos.
7. Permitir, pelo dashboard, silenciar ou ativar o buzzer e atualizar os trechos.

### Hardware

| Quantidade | Componente |
|---|---|
| 1 | ESP32 DevKit (NodeMCU) |
| 1 | Potenciômetro |
| 3 | LEDs (verde, amarelo e vermelho) |
| 3 | Resistores de 220 Ω |
| 1 | Buzzer |
| 2 | Protoboards |
| — | Jumpers e cabo USB |

### Software

| Ferramenta | Uso |
|---|---|
| VS Code + PlatformIO | Compilar e gravar o firmware (framework Arduino com FreeRTOS) |
| PubSubClient 2.8+ e ArduinoJson 7.2+ | Bibliotecas do firmware, instaladas pelo PlatformIO |
| Docker com Docker Compose | Subir o broker Mosquitto e a API |
| Python 3 | Simuladores (`paho-mqtt` 2.0+) e execução sem Docker |
| Navegador web | Abrir o dashboard |

O dashboard carrega Leaflet, MQTT.js e o mapa pela internet.

## Hardware e pinagem

Pinagem usada pelo firmware, definida em [`config.h`](esp32-esp8266/seguranca-viaria-recife/include/config.h):

| Componente | GPIO |
|---|---|
| Potenciômetro (sinal) | 34 |
| Buzzer | 18 |
| LED verde | 25 |
| LED amarelo | 26 |
| LED vermelho | 27 |

O potenciômetro é alimentado em 3V3 e GND. Cada LED usa um resistor de 220 Ω em série.

A pasta [`schematics/`](schematics) traz a versão inicial do circuito, feita no Wokwi:

- `diagram.json`: diagrama elétrico. Nele o buzzer está no GPIO 23; no firmware atual, usa-se o GPIO 18.
- `sketch.ino`: primeira versão da simulação. Usa outros tópicos MQTT e não se comunica com o dashboard atual.

## Estrutura do repositório

```
├── README.md
├── contratos.md                  # Formato das mensagens entre API, módulo e dashboard
├── docs/                         # Relatório técnico (modelo CSBC)
├── applications/
│   ├── frontend/index.html       # Dashboard web
│   └── backend/infra/
│       ├── docker-compose.yml    # Sobe o broker e a API
│       ├── mosquitto/            # Configuração do broker
│       ├── api-mock/             # API de trechos (FastAPI) e dados de demonstração
│       ├── simular_modulo.py     # Simula o ESP32
│       └── simular_painel.py     # Simula o dashboard no terminal
├── esp32-esp8266/
│   └── seguranca-viaria-recife/  # Projeto PlatformIO (firmware)
└── schematics/                   # Diagramas do circuito (Wokwi)
```

## Como executar

### 1. Clonar o repositório

```bash
git clone https://github.com/Vinib80/projeto-g3-seguranca-viaria.git
cd projeto-g3-seguranca-viaria
```

### 2. Subir o broker e a API

```bash
cd applications/backend/infra
docker compose up
```

- Mosquitto: porta **1883** (ESP32) e **9001** (WebSocket, dashboard)
- API: <http://localhost:8000/modulo/trechos>

<details>
<summary>Sem Docker</summary>

Instale o Mosquitto e, dentro de `applications/backend/infra`, rode:

```bash
mosquitto -c mosquitto/mosquitto.conf
```

Em outro terminal, na mesma pasta:

```bash
cd api-mock
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

</details>

### 3. Configurar o firmware

1. Descubra o IP do PC na rede: `ipconfig` (Windows) ou `ip addr` / `ifconfig` (Linux e macOS).
2. Em `esp32-esp8266/seguranca-viaria-recife/include/`, copie `segredos.exemplo.h` para `segredos.h`.
3. Preencha `WIFI_SSID`, `WIFI_SENHA` e `SERVIDOR_IP` (o IP do PC, nunca `localhost`).
4. Libere as portas 1883 e 8000 no firewall do PC.

O ESP32 e o PC precisam estar na mesma rede, de **2,4 GHz**. Se a rede da instituição bloquear a comunicação, use o hotspot do celular.

Sem o `segredos.h`, o firmware usa a rede do Wokwi e o broker público da HiveMQ. O `segredos.h` está no `.gitignore` e não deve ser enviado ao GitHub.

### 4. Gravar o ESP32

```bash
cd esp32-esp8266/seguranca-viaria-recife
pio run -t upload
pio device monitor
```

Também é possível usar os botões *Upload* e *Monitor* da extensão PlatformIO no VS Code.

### 5. Abrir o dashboard

Abra `applications/frontend/index.html` no navegador e clique em **Docker local**.

Para acessar um broker em outro PC, informe os endereços nos campos de conexão ou na URL:

```
index.html?broker=ws://192.168.0.10:9001&api=http://192.168.0.10:8000/modulo/trechos
```

### Testar sem o ESP32

Com o broker e a API no ar, dentro de `applications/backend/infra`:

```bash
pip install "paho-mqtt>=2"
python simular_modulo.py              # publica telemetria como o módulo
python simular_painel.py              # em outro terminal: mostra as mensagens
python simular_painel.py silenciar    # envia um comando ao módulo
```

## Comunicação

Os formatos completos estão em [`contratos.md`](contratos.md).

| Origem → destino | Protocolo | Endereço ou tópico | Conteúdo |
|---|---|---|---|
| API → módulo e dashboard | HTTP | `GET /modulo/trechos` | Lista de trechos |
| Módulo → dashboard | MQTT (QoS 0) | `cttu/modulo/01/telemetria` | Telemetria a cada 1 s |
| Dashboard → módulo | MQTT | `cttu/modulo/01/comando` | `silenciar`, `ativar_som`, `atualizar_trechos` |
| Módulo → dashboard | MQTT (retido, *last will*) | `cttu/modulo/01/status` | `online` ou `offline` |

Exemplo de telemetria:

```json
{"ts": 1732450000, "lat": -8.0012, "lon": -34.9301, "vel_kmh": 47, "trecho_id": "10-julho", "alerta": "vermelho"}
```

Exemplo de comando:

```json
{"acao": "silenciar"}
```

Os trechos ficam em [`trechos.json`](applications/backend/infra/api-mock/trechos.json). Uma lista de horas vazia (`"horas": []`) significa que o risco vale o dia todo. Depois de editar o arquivo, use o botão **Atualizar trechos** do dashboard.

## Firmware

O código está dividido em quatro tarefas FreeRTOS, que compartilham o estado com proteção por *mutex*:

| Tarefa | Núcleo | Prioridade | Função |
|---|---|---|---|
| `velocidade` | 1 | 2 | Lê o potenciômetro (0 a 120 km/h) com média móvel |
| `posicao` | 1 | 2 | Atualiza a posição na rota simulada |
| `alerta` | 1 | 3 | Avalia o risco e aciona LEDs e buzzer |
| `rede` | 0 | 1 | Wi-Fi, hora (NTP), trechos (HTTP) e MQTT |

| Arquivo | Conteúdo |
|---|---|
| `src/main.cpp` | Tarefas, rede e acionamento dos componentes |
| `include/config.h` | Pinos, rede, rota e trechos de reserva |
| `include/logica.h` | Regras de alerta e tratamento do JSON |

Os trechos são baixados novamente a cada 5 minutos. Se a API não responder, o módulo mantém os que já tem ou usa os trechos de reserva do `config.h`.

## Testes

- **Lógica do firmware no PC** (leitura dos trechos, regras de alerta, telemetria e comandos): siga [`test/host/README.md`](esp32-esp8266/seguranca-viaria-recife/test/host/README.md).
- **Regras do simulador**, dentro de `applications/backend/infra`:

```bash
python simular_modulo.py --teste
```

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| `[WiFi] reconectando...` sem parar | SSID ou senha errados, ou rede de 5 GHz |
| `[MQTT] falhou (rc=-2)` | IP errado, firewall ou broker fora do ar |
| `[API] falhou (-1)` | API fora do ar ou porta 8000 bloqueada |
| `"ts":0` na telemetria | Hora não sincronizada (sem acesso ao NTP) |
| Dashboard sem os trechos no mapa | API fora do ar ou URL errada |
| Porta 1883 em uso | Já existe um Mosquitto rodando no PC |

## Limitações e próximos passos

**Limitações atuais**

- Velocidade e posição são simuladas.
- Os trechos de risco são dados de demonstração.
- O broker aceita conexões sem usuário e senha, adequado apenas para uma rede local de testes.
- A telemetria não é armazenada: o dashboard mostra somente a sessão atual.

**Próximos passos**

- Obter a posição com um GPS NEO-6M.
- Obter a velocidade pelo barramento CAN do veículo.
- Substituir os dados de demonstração por dados reais de trechos de risco.

## Documentação

- Relatório técnico (modelo CSBC): [`docs/`](docs)
- Contrato de comunicação: [`contratos.md`](contratos.md)

## Integrantes

- Guilherme Mourão
- João Antônio Sampaio
- Lavínia Maranhão
- Luiz Felipe Soriano
- Maria Clara Neves
- Marina Hoffmann
- Rodrigo Tenório
- Vinícius Bernardo