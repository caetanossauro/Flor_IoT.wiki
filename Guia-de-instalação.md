# Guia de Instalação e Configuração

Este guia detalha os passos necessários para montar o hardware, configurar o ambiente de desenvolvimento e preparar os softwares (ESP8266 e Google Apps Script) para o seu sistema de monitoramento e controle ambiental da toca da Flor.

---

## 1. Materiais Necessários

Certifique-se de ter todos os componentes listados abaixo antes de iniciar a montagem:

* **Microcontrolador:** ESP8266 (Ex: NodeMCU ESP-12E)
* **Sensor:** DHT22 (Temperatura e Umidade)
* **Módulo Relé:** 1 canal (compatível com 3.3V do ESP8266)
* **Dispositivo de Aquecimento/Resfriamento:** (Ex: um pequeno aquecedor de terrário, lâmpada de cerâmica de baixa potência, ou ventilador pequeno, conectado ao relé. **Atenção: A escolha e segurança deste dispositivo são cruciais para o bem-estar do animal.**)
* **Cabos Jumper:** Macho-Macho e Macho-Fêmea
* **Mini Protoboard:** (Opcional, para montagem compacta na toca)
* **Fonte de Alimentação:** Cabo USB para o ESP8266 (e um adaptador de tomada USB), ou um power bank para mobilidade.
* **Computador:** O único software que iremos instalar é o Arduino Cloud Agent, para detectar a placa no ambiente cloud.
* **Conexão à Internet:** Para o ESP8266 e para o seu computador.

---

## 2. Montagem do Hardware

Siga o diagrama abaixo para conectar o sensor DHT22 e o módulo relé ao seu ESP8266.

**Conexões:**

* **Sensor DHT22:**
    * **Pino VCC (DHT22)** ao **3.3V (ESP8266)**
    * **Pino GND (DHT22)** ao **GND (ESP8266)**
    * **Pino Data (DHT22)** ao **D2 (ESP8266 - GPIO4)**
    * *Recomenda-se adicionar um resistor pull-up de 4.7kΩ a 10kΩ entre o pino Data e o VCC do DHT22, embora muitas vezes funcione sem ele para testes.*

* **Módulo Relé:**
    * **Pino VCC (Relé)** ao **3.3V/5V (ESP8266)** - *Atenção: Verifique a tensão de operação da bobina do seu relé. Muitos relés de 5V podem ser controlados por sinais de 3.3V do ESP8266, mas a alimentação da bobina pode precisar de 5V. Use 3.3V do ESP8266 para o VCC do relé se ele for um relé de 3.3V, caso contrário, use uma fonte externa de 5V e conecte apenas o GND e o pino IN ao ESP8266.*
    * **Pino GND (Relé)** ao **GND (ESP8266)**
    * **Pino IN (Relé)** ao **D1 (ESP8266 - GPIO5)**

* **Dispositivo de Aquecimento/Resfriamento:**
    * Conecte o dispositivo de aquecimento/resfriamento aos terminais de carga do relé (Normalmente Aberto - NO e Comum - COM, ou Normalmento Fechado - NC e Comum - COM, dependendo da lógica desejada). **Siga rigorosamente as instruções de segurança do fabricante do relé e do dispositivo para evitar choques elétricos ou superaquecimento.**

* **Considerações para a Toca da Flor:**
    * Considere um invólucro (caixa) para proteger o circuito do ESP8266 e do relé contra umidade e poeira dentro da toca da Flor.
    * Posicione o sensor DHT22 de forma que ele meça a temperatura e umidade representativas do ambiente onde a Flor realmente está.

---

## 3. Configuração do Software

### 3.1. Configuração do Google Sheets e Apps Script

Este é o "cérebro" da sua parte de nuvem, onde os dados serão armazenados.

1.  **Crie uma Nova Planilha Google Sheets:**
    * Acesse [Google Sheets](https://docs.google.com/spreadsheets/u/0/) com sua conta Google.
    * Crie uma nova planilha em branco.
    * **Recomendação:** Nomeie as colunas da sua planilha na primeira linha para facilitar a organização. Sugestões: `"Data"`, `"Hora"`, `"Dispositivo"`, `"Temperatura (°C)"`, `"Umidade (%)"`.

2.  **Crie e Publique o Google Apps Script:**
    * Na sua planilha recém-criada, vá em `Extensões > Apps Script`. Uma nova aba será aberta com o editor de scripts.
    * No editor, você verá um arquivo "Código.gs" (ou "Code.gs"). Apague qualquer conteúdo existente nele.
    * Copie e cole o conteúdo do arquivo src/Código_appscript.js (encontrado no repositório GitHub) no editor de scripts.
    * **Altere o "planilhaID":** No código JavaScript, localize a linha "var planilhaID = 'ID-DA-SUA-PLANILHA';". Substitua "'ID-DA-SUA-PLANILHA'" pelo ID da sua planilha Google Sheets. Você encontra o ID na URL da sua planilha, entre `/d/` e `/edit/`. Ex: `https://docs.google.com/spreadsheets/d/SEU_ID_DA_PLANILHA_AQUI/edit#gid=0`.
    * **Salve o script:** Clique no ícone de disquete (Salvar projeto) ou use "Ctrl + S" (ou "Cmd + S"). Você pode nomear o projeto (ex: "MonitorFlor_WebApp").

3.  **Implante o Script como Web App:**
    * No editor do Apps Script, clique em "Implantar (Deploy) > Nova implantação".
    * Uma janela "Nova implantação" será aberta.
    * Clique na engrenagem ao lado de "Selecionar tipo" e escolha **"Aplicativo da Web"**.
    * **Configure os Detalhes da Implantação:**
        * **Descrição da implantação:** (Opcional) Adicione uma breve descrição, ex: "Web App para receber dados do ESP8266".
        * **Executar como:** Selecione **"Eu"** (seu e-mail). Isso significa que o script será executado com suas permissões.
        * **Quem tem acesso:** Selecione **"Qualquer pessoa"**. Isso é crucial para que o ESP8266 possa enviar dados sem autenticação complexa.
    * Clique em **"Implantar"**.
    * **Autorize o Script (primeira vez):** O Google pedirá permissão para que o script acesse suas planilhas.
        * Clique em "Revisar permissões".
        * Selecione sua conta Google.
        * Clique em "Permitir" nas telas seguintes.
    * Após a autorização e o deploy, você verá uma janela com a **"URL do aplicativo da Web"**. **COPIE ESTA URL COMPLETA!** Ela será algo como "https://script.google.com/macros/s/AKfycbz_SEU_ID_DA_IMPLANTACAO/exec". Você precisará apenas da parte do ID ("AKfycbz_SEU_ID_DA_IMPLANTACAO") para o código do ESP8266.

### 3.2. Configuração do Código ESP8266 (Arduino Cloud)

Esta parte prepara o microcontrolador para se conectar à sua rede Wi-Fi e enviar dados.

1.  **Acessando a IDE:**
    * Acesse "https://app.arduino.cc/" crie uma conta (gratuita).

2.  **Crie uma thing:**
    * Vá em "Things > + Things > Associated Device"
    * Associe o dispositivo:
        * Com o ESP 8266 conectado ao computador e com o Arduino Cloud executando
        * Clique em "Select device"
        * Escolha "Third party device"
        * Selecione o tipo de dispositivo (ESP 8266)
        * Em "Select model", escolha "NodeMCU 1.0 (ESP-12E Modeule)"
        * Dê um nome para o seu dispositivo
        * Antes de finalizar salve o PDF do arquivo que contém o Id do dispositivo e a secret key
        * Se o Arduino Cloud estiver ativo ele vai mostrar o seu dispositivo na tela.

    * Conecte ao seu Wifi:
        * Abaixo de "Associated Device" terá "Network"
        * Clique em "Configure"
        * Preencha os campos com o nome do seu WIFI, a senha e a secret key do seu dispositivo (obtido no passo anterior)
        * Salve as configurações.       

3.  **Código do ESP 8266:**
    * Copie e cole o conteúdo do arquivo src/Flor_IoT_jul21a.ino em Sketch onde terá um codigo com o final .ino
    * Não edite o código do arquivo thingProperties.h

4.  **Faça o Upload do Código:**
    * Clique no botão "Upload" (seta para a direita) para compilar e enviar o código para o ESP8266.

5.  **Monitore o Funcionamento:**
    * Após o upload, abra o Serial Monitor na Arduino Cloud ("Serial Monitor").
    * Defina a taxa de comunicação (baud rate) para "115200" (conforme "Serial.begin(115200)" no código).
    * Você verá as mensagens de conexão Wi-Fi, leituras do sensor, o status do relé e as mensagens de envio de dados para a planilha.

---

## 4. Verificação Final

* **Planilha Google Sheets:** Abra sua planilha e verifique se novas linhas estão sendo adicionadas com os dados de temperatura e umidade a cada 30 minutos.
* **Relé:** Observe o comportamento do relé. Ele deve ligar quando a temperatura cair abaixo de 26°C e desligar quando subir acima ou igual a 26°C.

