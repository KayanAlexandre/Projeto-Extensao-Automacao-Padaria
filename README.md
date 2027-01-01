# Automação para Padaria com Arduino

## Sobre o projeto

Este projeto foi desenvolvido como atividade de extensão do curso de Análise e Desenvolvimento de Sistemas da Estácio, com o objetivo de aplicar conhecimentos de programação, eletrônica e automação na resolução de problemas reais.

Em parceria com a Padaria Pão Rei, identificamos algumas dificuldades enfrentadas pela proprietária do estabelecimento e desenvolvemos duas soluções utilizando Arduino: um sistema de monitoramento de temperatura de estufa e um dispensador automático de açúcar.

## 1. Sistema de monitoramento de temperatura da estufa

A primeira solução surgiu da necessidade de acompanhar as variações de temperatura da estufa utilizada para armazenar os salgados da padaria.

Desenvolvemos um sistema capaz de monitorar a temperatura em tempo real, auxiliando a proprietária na identificação de alterações e emitindo alertas sempre que a temperatura estivesse fora da faixa configurada.

### Funcionalidades

- Monitoramento da temperatura em tempo real.
- Exibição da temperatura em um display LCD.
- Indicação visual através de LED.
- Alerta sonoro quando a temperatura estiver acima ou abaixo dos limites configurados.

### Componentes utilizados

- Arduino Uno.
- Sensor de temperatura DS18B20.
- Display LCD com módulo I2C.
- Buzzer.
- LED.
- Protoboard.
- Resistores e jumpers.

### Protótipo apresentado à cliente

<img src="imagens/monitoramento-estufa.jpeg" width="600">

### Código-fonte

[Acessar código do monitoramento de temperatura](monitoramento-estufa/monitoramento_estufa.ino)

---

## 2. Dispensador automático de açúcar

Após a apresentação do sistema de monitoramento de temperatura à proprietária, desenvolvemos uma segunda solução com o objetivo de proporcionar maior praticidade no momento de adoçar o café.

O funcionamento consiste no acionamento de um botão que ativa um servomotor, responsável pela liberação do açúcar armazenado no recipiente.

### Funcionalidades

- Acionamento por botão.
- Liberação automatizada de açúcar.
- Controle de abertura e fechamento através de um servomotor.
- Maior praticidade durante o atendimento.

### Componentes utilizados

- Arduino Uno.
- Servomotor MG90.
- Botão de acionamento.
- Funil.
- Recipiente para armazenamento de açúcar.
- Jumpers e protoboard.

### Protótipo apresentado à cliente

<img src="imagens/dispensador-feira.jpeg" width="450">

### Código-fonte

[Acessar código do dispensador automático de açúcar](dispensador-acucar/dispensador_acucar.ino)

---

## Tecnologias utilizadas

- C/C++
- Arduino IDE
- Sistemas embarcados
- Sensores e atuadores
- Internet das Coisas (IoT)
- Automação e prototipagem eletrônica

### Bibliotecas utilizadas

- OneWire
- DallasTemperature
- Wire
- LiquidCrystal_I2C
- Servo

## Desenvolvimento e montagem

Durante o desenvolvimento dos projetos, realizamos a montagem dos circuitos eletrônicos, programação dos microcontroladores, integração dos componentes e testes de funcionamento.

Também foram realizados ajustes no hardware e no software para solucionar dificuldades encontradas durante a prototipagem.

### Registros do desenvolvimento

<img src="imagens/montagem-estufa.jpg" width="48%">
<img src="imagens/montagem-dispensador-padaria.jpg" width="48%">

## Apresentação na feira universitária

Os projetos foram apresentados na feira universitária da Estácio, Campus Campo Grande, evento que contou com a presença de mais de 100 pessoas.

Durante a apresentação, demonstramos o funcionamento dos protótipos, explicamos as tecnologias utilizadas e apresentamos os benefícios que as soluções poderiam proporcionar ao estabelecimento.

### Registros da apresentação

<img src="imagens/feira-universitaria.jpeg" width="48%">
<img src="imagens/equipe.jpeg" width="48%">

### Vídeo da apresentação

[Assista à apresentação do projeto na feira universitária](https://youtu.be/s34pEBPmzNA?si=fKd9KlP_L_DGZajL)

## Resultados

As soluções desenvolvidas receberam um retorno positivo da proprietária da Padaria Pão Rei, que reconheceu a utilidade dos projetos em suas atividades diárias.

Além de atender às necessidades identificadas, o projeto nos proporcionou a oportunidade de aplicar conhecimentos acadêmicos em um cenário real, envolvendo desde o levantamento de requisitos até a construção e apresentação dos protótipos.

## Conhecimentos e habilidades desenvolvidas

- Programação de microcontroladores.
- Integração entre hardware e software.
- Montagem de circuitos eletrônicos.
- Utilização de sensores e atuadores.
- Identificação e resolução de problemas.
- Levantamento de requisitos.
- Desenvolvimento de protótipos.
- Trabalho em equipe.
- Comunicação com clientes.
- Apresentação de soluções tecnológicas.

## Integrantes

- Kayan Alexandre
- Richard Lee
- Caio Miranda
- Juan Aquino

## Informações acadêmicas

**Instituição:** Estácio — Campus Campo Grande, Rio de Janeiro.

**Curso:** Análise e Desenvolvimento de Sistemas.

**Disciplina:** Aplicação Cloud, IoT e Indústria 4.0 em Python.

**Período de desenvolvimento:** 08/05/2026 a 18/06/2026.

**Parte interessada:** Padaria Pão Rei.
