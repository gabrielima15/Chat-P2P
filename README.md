# PEER-TO-PEER (P2P) AVANÇADO  
<br>

## Objetivos:
<br>

### - Implementar um sistema de comunicação P2P utilizando sockets TCP. <br>

### - Compreender o funcionamento de conexões simultâneas com threads. <br>

### - Identificar os desafios de sincronização e reconexão entre peers. <br>

### - Aplicar conceitos de redes e programação concorrente em Python. <br>

## Introdução: <br>

### Este projeto implementa um sistema de chat ponto-a-ponto (P2P) com até 4 usuários, usando sockets TCP e threads em Python. <br>

### Cada peer atua simultaneamente como servidor (escutando conexões) e cliente (conectando a outros peers). <br>

## Recursos implementados: <br>

### - Comunicação em tempo real entre peers conectados. <br>

### - Envio e recebimento simultâneo de mensagens (usando threads). <br>

### - Reconexão automática caso peers ainda não estejam disponíveis. <br>

### - Identificação das mensagens pelo nome de usuário. <br>

## Como usar: <br>

### 1. Salve o código com o nome 'chat_p2p.py'. <br>

### 2. Abra 4 terminais. <br>

### 3. Execute em cada terminal: python chat_p2p.py. <br>

### 4. Informe um nome de usuário e uma porta (5000, 5001, 5002, 5003). <br>

### 5. Digite mensagens para enviar a todos os conectados. <br>

### 6. Digite 'sair' para encerrar.