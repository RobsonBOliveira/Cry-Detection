# Cry Detection 👶

Sistema embarcado de monitoramento inteligente capaz de identificar o choro de bebês por meio de classificação de áudio utilizando Machine Learning.

## 📌 Sobre o projeto

O **Cry Detection** é um protótipo de babá eletrônica inteligente desenvolvido com o objetivo de detectar automaticamente o choro de bebês por meio de um microcontrolador.

O sistema realiza a captura contínua de áudio pelo microfone, processa os sinais utilizando um modelo de aprendizado de máquina e identifica se o som corresponde a um choro ou a outros ruídos do ambiente.

A classificação é executada localmente no dispositivo, permitindo o monitoramento sem depender de uma conexão constante com a internet.

## 🎯 Objetivos

- Capturar continuamente o áudio do ambiente.
- Identificar sons de choro utilizando Machine Learning.
- Diferenciar o choro de outros sons e ruídos.
- Executar a inferência diretamente no microcontrolador.
- Fornecer uma indicação visual do estado de monitoramento.

## 🛠️ Tecnologias utilizadas

- **Arduino Nano 33 BLE Sense:** microcontrolador responsável pela aquisição e processamento do áudio.
- **Edge Impulse:** plataforma utilizada para treinamento e desenvolvimento do modelo de classificação.
- **TinyML:** execução de modelos de aprendizado de máquina em dispositivos embarcados.
- **Arduino IDE:** desenvolvimento e carregamento do firmware.

## ⚙️ Funcionamento

O funcionamento do Cry Detection é dividido em quatro etapas:

1. **Captura de áudio:** o microfone integrado à placa captura continuamente os sons do ambiente.
2. **Processamento:** os sinais de áudio são organizados em janelas e preparados para a inferência.
3. **Classificação:** o modelo identifica uma das duas classes:
   - `CRY`: choro de bebê.
   - `NO CRY`: ausência de choro.
4. **Indicação visual:** o LED RGB integrado à placa informa o resultado do monitoramento.

## 🚨 Sistema de detecção

Para reduzir falsos positivos causados por ruídos isolados, o projeto utiliza uma lógica de confirmação temporal.

Parâmetros iniciais:

| Parâmetro | Valor |
|---|---|
| Limiar de confiança | 78% |
| Confirmações consecutivas | 2 |
| Classes | CRY / NO CRY |

O LED vermelho somente é acionado quando o modelo identifica a classe `CRY` com confiança igual ou superior a 78% em duas classificações consecutivas.

Caso essa condição não seja atendida, o LED verde permanece aceso.

### Indicadores LED

| LED | Significado |
|---|---|
| 🟢 Verde | Choro não confirmado |
| 🔴 Vermelho | Choro confirmado |

## 📂 Estrutura do projeto

```text
Cry-Detection/
├── firmware/
│   └── Cry-Detection.ino
├── README.md
└── modelo/
    └── Cry-Detection_inferencing/
```

## 🚀 Como executar

1. Instale a Arduino IDE.
2. Configure o suporte à placa Arduino Nano 33 BLE Sense.
3. Treine e exporte o modelo de classificação no Edge Impulse como uma biblioteca Arduino.
4. Adicione a biblioteca exportada ao ambiente Arduino.
5. Abra o firmware do Cry Detection.
6. Selecione a placa e a porta serial correspondentes.
7. Compile e carregue o código no microcontrolador.
8. Abra o Serial Monitor para acompanhar as classificações realizadas.

## ⚠️ Aviso

O Cry Detection é um protótipo acadêmico e experimental. Não é um dispositivo médico ou equipamento de segurança certificado e não substitui a supervisão de um adulto.

## 👥 Equipe

Projeto desenvolvido como atividade acadêmica do curso de Ciência da Computação da Universidade Federal Rural do Semi-Árido (UFERSA).