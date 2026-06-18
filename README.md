# Genius-Game
# Jogo da Memória Interativo com Arduino

## Descrição

Este projeto implementa um jogo da memória inspirado no clássico **Genius (Simon Game)** utilizando Arduino. O sistema gera sequências aleatórias de cores e sons que devem ser reproduzidas pelo jogador.

A interação é realizada através de um **sensor ultrassônico**, que identifica a posição da mão do usuário, e de um **botão de confirmação** para registrar a escolha.

O jogo aumenta progressivamente a dificuldade reduzindo o tempo de exibição das sequências conforme o jogador avança.

---

## Funcionalidades

* Geração aleatória de sequências de cores.
* Reprodução visual utilizando LEDs.
* Reprodução sonora utilizando buzzer.
* Leitura de gestos através de sensor ultrassônico.
* Confirmação da jogada por botão.
* Aumento gradual da dificuldade.
* Indicação de erro por LED dedicado e sinal sonoro.
* Vinheta especial a cada 5 fases concluídas.
* Animação final ao completar 50 rodadas.

---

## Hardware Utilizado

### Componentes

* Arduino Uno (ou compatível)
* Sensor ultrassônico HC-SR04
* LED RGB (ou LEDs individuais)
* LED indicador de erro
* Buzzer passivo
* Push Button
* Resistores adequados
* Protoboard e jumpers

---

## Mapeamento de Pinos

| Componente                  | Pino |
| --------------------------- | ---- |
| Trigger Sensor Ultrassônico | 4    |
| Echo Sensor Ultrassônico    | 5    |
| Botão                       | 6    |
| Buzzer                      | 7    |
| LED Verde                   | 11   |
| LED Azul                    | 12   |
| LED Vermelho                | 13   |
| LED Erro                    | 10   |

---

## Como Jogar

1. O sistema exibe uma sequência de cores acompanhada por sons.
2. O jogador deve memorizar a sequência.
3. Utilizando a mão diante do sensor ultrassônico, escolha uma cor conforme a distância detectada.
4. Pressione o botão para confirmar a seleção.
5. Repita toda a sequência corretamente para avançar para a próxima rodada.
6. Caso ocorra um erro, o jogo reinicia do início.

---

## Mapeamento das Cores por Distância

| Distância Detectada | Cor      |
| ------------------- | -------- |
| 0 cm – 10 cm        | Vermelho |
| 10 cm – 20 cm       | Azul     |
| 20 cm – 30 cm       | Verde    |
| 30 cm – 40 cm       | Amarelo  |

---

## Sistema de Dificuldade

A cada 5 rodadas concluídas:

* A velocidade de exibição da sequência aumenta.
* O tempo de resposta do jogador permanece limitado.
* O desafio torna-se progressivamente mais difícil.

Tempo inicial de exibição:

* 1000 ms por elemento da sequência.

Tempo mínimo:

* 400 ms por elemento.

---

## Estrutura do Código

### setup()

Responsável pela inicialização:

* Configuração dos pinos.
* Inicialização da comunicação serial.
* Inicialização da semente aleatória.

### loop()

Controla o fluxo principal do jogo:

* Geração de novas cores.
* Exibição da sequência.
* Captura das escolhas do jogador.
* Verificação de acertos.
* Controle de avanço e reinício.

### controlador_jogo()

Reproduz visualmente e sonoramente a sequência atual.

### controlador_escolha()

Lê as escolhas do jogador e valida a sequência inserida.

### lerDistancia()

Realiza a leitura da distância utilizando o sensor ultrassônico HC-SR04.

### ligar_led()

Controla as combinações de LEDs correspondentes às cores do jogo.

### vinheta_5_fases()

Executa uma animação sonora e visual a cada cinco fases concluídas.

### vinheta_final()

Executa a melodia de vitória ao completar 50 rodadas.

---

## Compilação

1. Abra o projeto na Arduino IDE.
2. Selecione a placa correspondente.
3. Conecte o Arduino via USB.
4. Faça o upload do código.

---

## Possíveis Melhorias

* Armazenamento de recordes em EEPROM.
* Display LCD para exibir pontuação.
* Sistema de níveis configuráveis.
* Modo multiplayer.
* LEDs endereçáveis (NeoPixel).
* Efeitos sonoros mais elaborados.
* Interface gráfica para monitoramento serial.

---

## Autor

Projeto acadêmico desenvolvido em Arduino/C++ para demonstração de conceitos de:

* Programação embarcada
* Sensores ultrassônicos
* Interação homem-máquina
* Lógica de jogos
* Sistemas eletrônicos digitais

---

## Licença

Este projeto pode ser utilizado para fins educacionais e acadêmicos.
