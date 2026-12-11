# 🏖️ Robô Autônomo de Limpeza Costeira e Monitoramento Ambiental (RALCMA)

Henrique de Oliveira & Paulo Vieira

> Sistema robótico móvel baseado em ESP32 e visão computacional para detecção e coleta de pequenos resíduos sólidos na faixa de areia de praias e lagoas, integrado a uma plataforma web de georreferenciamento e monitoramento costeiro no estado de Alagoas.

## 👁️ Visão Geral

O **Sistema de Limpeza Costeira Automatizada** atua na mitigação da poluição por microrresíduos (plásticos, tampas, bitucas e fragmentos) em ambientes litorâneos e lagunares.

A operação é realizada por um **Robô coletor Compacto controlado por ESP32**, equipado com câmera embarcada para identificação visual dos detritos na areia e mecanismo de coleta seletiva. Cada sessão de limpeza tem suas coordenadas registradas e consolidadas em uma **Plataforma Web Interativa** com o mapa de Alagoas exibindo os pontos de atuação do robô acompanhados de dados gerais de tábua de marés e condições climáticas locais.

## 📡 Arquitetura do Sistema

O ecossistema é estruturado em três módulos integrados que conectam a operação física na areia à visualização pública dos dados ambientais:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. ROBÔ MÓVEL DE COLETA COSTEIRA (Hardware & Embarcados)               │
│    • Locomoção adaptada para deslocamento leve em terreno arenoso       │
│    • Microcontrolador ESP32 gerenciando tração, sensores e atuação      │
│    • Câmera embarcada com visão computacional para detecção de resíduos  │
│    • Mecanismo coletor acionado sob demanda e registro de geolocalização│
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Envio de Logs (Coordenadas & Coletas)
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 2. SERVIÇO DE DADOS E INTEGRAÇÃO AMBIENTAL (Backend & APIs)             │
│    • Armazenamento do histórico de operações, rotas e volume recolhido  │
│    • Integração com serviços externos de meteorologia e tábua de marés  │
│    • Consolidação geoespacial dos trechos monitorados em Alagoas        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ API REST / JSON
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 3. PLATAFORMA WEB DE MONITORAMENTO COSTEIRO (Frontend & Mapa)           │
│    • Mapa interativo do litoral e lagoas do estado de Alagoas           │
│    • Marcadores georreferenciados com status e histórico de limpeza     │
│    • Painel informativo com previsão do tempo, ventos e nível da maré  │
└─────────────────────────────────────────────────────────────────────────┘
```