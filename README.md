# Semáforos em um Cruzamento com Arduino

# Descrição
Este é o meu primeiro projeto de eletrônica com Arduino.

Dois semáforos que simulam o cruzamento de uma rua ou avenida com dois conjutos de LEDS (Via A e Via B).
Os sinais se alternam e ambos ficam vermelhos durante a transição para garantir segurança.

#Objetivos
- Praticar lógica de programação com Arduino
- Controlar múltiplas saídas digitais simultaneamente
- Implementa uma máquina de estado com etapas (tendo a visão de dominar sistemas embarcados futuramente)
- Simular um cruzamento urbano de dois sentidos
- Concluir meu primeiro projeto

# Componentes utilizados
Arduino UNO 1
LED Verde 2
LED Amarelo 2
LED Vermelho 3
Resistores 3 1kΩ
Resistores 3 5kΩ (numero de resistores de 1k no momento de execução do projeto eram insuficientes)
Jumpers (macho-macho) vários

# Esquema de montagem
VIA A - LED Verde - Pino 2
VIA A - LED Amarelo - Pino 3
VIA A - LED Vermelho - Pino 4
VIA B - LED Verde - Pino 9
VIA B - LED Amarelo - Pino 10
VIA B - LED Vermelho - Pino 11

[Ver foto do projeto](Imagens/semaforos_normal.jpeg)

Todos os LEDs ligados em seus respectivos pinos digitais com um resistor em série de 1kΩ na Via A e 5kΩ na Via B e o negativo de todos ligados no GND do Arduíno.

# Demonstração 

[Ver vídeo do projeto](Vídeos/projeto_eletronica_semaforo.mp4)


# O que aprendi com esse projeto
- Programação: Usei pinMode(), digitalWrite() e delay() para controlar os LEDS.
- Lógica: entendi como funciona uma máquina de estados com 6 etapas
- Eletrônica: Aprendi a montar um circuito na protoboard com resistores e LEDS e como a energia percorre a placa
- Sincronismo: Compreendi como duas vias de alternam  com um tempo de segurança
- Escala: Reduzi o tempo em 10x para facilitar a visualização do projeto
