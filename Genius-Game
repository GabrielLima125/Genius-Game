const byte d_sensor1 = 4;
const byte d_sensor2 = 5;
const byte botao = 6;
const byte buzzer = 7;
const byte led = 11;
const byte led_erro = 10;

const int n_do = 262;
const int n_re = 294;
const int n_mi = 330;
const int n_fa = 349; 
const int n_si = 440;

byte randNum = 0;
int rodada = 0;
long dist = 0;
bool enviar = false;
int timer = 500;

int cores[50];
int sequencia[50];
bool seq_correta = false;
int t_delay = 0;
byte dif = 0;

void setup()
{
  Serial.begin(9600);
  pinMode(d_sensor1, OUTPUT);
  pinMode(d_sensor2, INPUT);
  pinMode(botao, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);
  pinMode(led+1, OUTPUT);
  pinMode(led+2, OUTPUT);
  pinMode(led_erro, OUTPUT);
  randomSeed(analogRead(0));
}

void loop()
{
  seq_correta = true;
  if (rodada == 50) {
	vinheta_final();
  	rodada = 0; 
  }

  randNum = random(1,5);
  switch (randNum) {
    case 1: 
      cores[rodada] = 1;
      break;
    case 2: 
      cores[rodada] = 2;
      break;
    case 3: 
      cores[rodada] = 3;
      break;
    default: 
      cores[rodada] = 4;
      break;
  }

  controlador_jogo(rodada);
  seq_correta = controlador_escolha(rodada);
  
  rodada++;
  
  if (seq_correta == false) {
    rodada = 0; 
  }
  
  vinheta_5_fases(rodada-1);
  delay(1000);
}

int dificuldade(byte rodada) {
  int res = 1000;
  dif = rodada/5;
  
  for (int i = 0; i < dif; i++) {
    if (rodada != 0 && res >= 400) {
    	res-= 100;
    }
  }
  
  return res;
}

void controlador_jogo(byte rodada) {
  t_delay = dificuldade(rodada-1);
  
  for (int i = 0; i < rodada; i++) {
    if (cores[i] == 1){
      ligar_led(true, false, false); 
      tone(buzzer, n_do, t_delay-200); 
    }
    if (cores[i] == 2){
      ligar_led(false, true, false); 
      tone(buzzer, n_re, t_delay-200); 
    }
    if (cores[i] == 3){
      ligar_led(false, false, true); 
      tone(buzzer, n_mi, t_delay-200); 
    }
    if (cores[i] == 4){
      ligar_led(true, false, true); 
      tone(buzzer, n_fa, t_delay-200); 
    }
  	delay(t_delay);
    noTone(buzzer);
  }
}

bool controlador_escolha(int rodada) {
  if (rodada != 0) { Serial.print("RODADA: "); Serial.println(rodada); }

  for (int j = 0; j < rodada; j++) {
    int i = 0;
    while (i <= timer && enviar == false) {
      ligar_led(false,false,false);
      dist = lerDistancia(d_sensor1, d_sensor2);
      
      if (0 <= dist && dist <= 40) {
      	enviar = digitalRead(botao);
   
        if (0 <= dist && dist < 10){
          ligar_led(true, false, false);
          if (enviar == true || i == timer) {
            sequencia[j] = 1;
            tone(buzzer, n_do, 500);
            Serial.println("Escolheu: vermelho");
          }
        } 
        else if (10 <= dist && dist < 20){
          ligar_led(false, true, false); 
          if (enviar == true || i == timer) {
            sequencia[j] = 2;
            tone(buzzer, n_re, 500);	
            Serial.println("Escolheu: azul");
          }
        }
        else if (20 <= dist && dist < 30){
          ligar_led(false, false, true);
          if (enviar == true || i == timer) {
            sequencia[j] = 3;
            tone(buzzer, n_mi, 500); 
            Serial.println("Escolheu: verde");
          }
        } 
        else if (30 <= dist && dist < 40) {
          ligar_led(true, false, true); 
          if (enviar == true || i == timer) {
            sequencia[j] = 4;
            tone(buzzer, n_fa, 500);
            Serial.println("Escolheu: amarelo");
          }
        }
      }
      
      if (i == timer && (dist > 40 || dist < 0)) {
        seq_correta = false; 
        break;
      }
      
      i++;
      delay(10);
    }
    
    enviar = false;
    if (seq_correta == true) {
      seq_correta = seq_correta && (sequencia[j] == cores[j]);
    }
    
    if (seq_correta == false) {
      digitalWrite(led_erro, HIGH);
      tone(buzzer, 200, 150);
      delay(200);
      tone(buzzer, 100, 300); 
      delay(750);
      digitalWrite(led_erro, LOW);
      break;
    }
    delay(750);
  }  
  return seq_correta;
}

long lerDistancia(int triggerPin, int echoPin)
{
  pinMode(triggerPin, OUTPUT); 
  digitalWrite(triggerPin, LOW);
  delayMicroseconds(2);
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);
  pinMode(echoPin, INPUT);
  return 0.01723*pulseIn(echoPin, HIGH);
}

void ligar_led(bool vermelho, bool azul, bool verde) {
  if (vermelho == true) {
    digitalWrite(led+2, HIGH);
  } else {
    digitalWrite(led+2, LOW);
  }
  
  if (azul == true) {
    digitalWrite(led+1, HIGH);
  } else { 
    digitalWrite(led+1, LOW);
  }
  
  if (verde == true) {
    digitalWrite(led, HIGH); 
  } else {
    digitalWrite(led, LOW); 
  }
}

void vinheta_5_fases(int rodada) {
  if (((rodada) % 5 == 0) && rodada!=0) {
    tone(buzzer, 523, 180);
    ligar_led(true, false, false);
    delay(220);

    tone(buzzer, 659, 180); 
    ligar_led(false, true, false);
    delay(220);

    tone(buzzer, 784, 180); 
    ligar_led(false, false, true);
    delay(220);

    tone(buzzer, 1047, 300); 
    ligar_led(true, false, true);
    delay(350);

    noTone(buzzer);
    delay(500);
  }
}

void vinheta_final() {
  tone(buzzer, 523, 180);
  delay(220);

  tone(buzzer, 659, 180);
  delay(220);

  tone(buzzer, 784, 180); 
  delay(220);

  tone(buzzer, 1047, 350); 
  delay(420);

  tone(buzzer, 988, 180); 
  delay(220);

  tone(buzzer, 1047, 180); 
  delay(220);

  tone(buzzer, 1175, 250); 
  delay(320);

  tone(buzzer, 1319, 500); 
  delay(650);
}
