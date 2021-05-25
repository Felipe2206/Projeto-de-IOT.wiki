float cm,duracao; // comprimento da onda
const int trig = 8; // transmissao
const int echo = 9; // recepcao

const byte led = 12; //PORTA 12 UTILIZADA PELO LED
const int motor = 11; //PORTA 11 UTILIZADA PELO MOTOR

void setup() {
  Serial.begin(9600);
  pinMode(led, OUTPUT);
  pinMode(motor, OUTPUT); 
  pinMode(trig, OUTPUT); 
  pinMode(echo, INPUT);
  pinMode(10, OUTPUT);
}

void loop() {
  cm =  distancia(); // distancia em centímetros
  Serial.print("Distancia: ");
  Serial.print(cm);
  Serial.print("Cm: ");
  Serial.println();
  
  if(cm <= 20) { //SE A DISTÂNCIA CAPTADA PELO SENSOR FOR MENOR, HÁ ACÚMULO DE RESÍDUO
    digitalWrite(led, HIGH); // LIGA O LED, LUZ DE EMERGÊNCIA
    digitalWrite(10, HIGH);
    digitalWrite (motor, HIGH); // ACIONA O MOTOR PARA TRITURAR RESÍDUOS ACUMULADOS

  }
  
  else {
    digitalWrite(led, LOW); //DESLIGA O LED AO REDUZIR O ACÚMULO DE MATERIAL
    digitalWrite(10, LOW);
    digitalWrite (motor, LOW); // DESLIGA MOTOR
  }
  
  delay(100);
}

// funcao que calcula distancia
float distancia()
{  
  // apenas para limpar o pino transmissor, cortar o sinal e aguardar 5us segundos  
  // (recomendado p/ melhor funcionamento) 
  digitalWrite(trig, LOW);
  delayMicroseconds(5); 
  // envio do pulso de ultrassom 
  digitalWrite(trig, HIGH); 
  // aguarda 10 microsegundos / tempo para o pulso ir e voltar para a leitura
  delayMicroseconds(10);
  // desliga o pino que envia para habiliar o pino que recebe
  digitalWrite(trig, LOW);
  // calcula a duracao em microsegundos do pulso para ir e voltar 
  duracao = pulseIn(echo, HIGH);
  // velocidade do som 343 m/s -> 34300 cm / 1000000 us -> 0.00343
  float calcDistancia= (duracao/2) * 0.0343; // em centímetro
  if (calcDistancia>=331){ // fora do limite do sensor
      calcDistancia=0;
  }
  return calcDistancia;  
}