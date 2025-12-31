# Tuya BLE - Home Assistant Custom Integration

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![GitHub Release](https://img.shields.io/github/release/caiosantossp/tuya_ble.svg)](https://github.com/caiosantossp/tuya_ble/releases)

Integração personalizada do Home Assistant para dispositivos Tuya BLE (Bluetooth Low Energy).

## 📋 Descrição

Esta integração permite controlar dispositivos Tuya que utilizam Bluetooth Low Energy (BLE) diretamente no Home Assistant, sem necessidade de hub ou gateway adicional.

### Dispositivos Suportados

- Fingerbots
- Sensores de temperatura/umidade
- Fechaduras inteligentes
- Termostatos
- E outros dispositivos Tuya BLE

## 🔧 Instalação

### Via HACS (Recomendado)

1. Abra o HACS no Home Assistant
2. Clique em "Integrações"
3. Clique no menu (três pontos) no canto superior direito
4. Selecione "Repositórios personalizados"
5. Adicione a URL: `https://github.com/caiosantossp/tuya_ble`
6. Selecione a categoria "Integration"
7. Clique em "Adicionar"
8. Procure por "Tuya BLE" e instale
9. Reinicie o Home Assistant

### Manual

1. Baixe a pasta `custom_components/tuya_ble` deste repositório
2. Copie para `<config>/custom_components/tuya_ble`
3. Reinicie o Home Assistant

## ⚙️ Configuração

1. Vá em **Configurações** → **Dispositivos e Serviços**
2. Clique em **Adicionar Integração**
3. Procure por "Tuya BLE"
4. Siga as instruções para configurar suas credenciais Tuya IoT

### Pré-requisitos

Você precisa de uma conta no [Tuya IoT Platform](https://iot.tuya.com/) com:
- Access ID
- Access Secret
- Usuário e senha do app Tuya Smart ou Smart Life

## 📝 Notas

- Esta integração foi modificada para ser compatível com Home Assistant 2024.x+
- Requer a integração oficial Tuya configurada
- Requer adaptador Bluetooth no servidor Home Assistant

## 🐛 Problemas Conhecidos

Se você encontrar o erro "Invalid handler specified", certifique-se de estar usando a versão mais recente desta integração.

## 📄 Licença

Este projeto é baseado no trabalho original de [@PlusPlus-ua](https://github.com/PlusPlus-ua).

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests.
