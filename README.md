# sensor-de-chuva-com-servo-arduino

Exemplo de código que utiliza um sensor de chuva analógico, que dectecta um valor de 0 a 1023 em umidade
que após chegar a placa(Arduino Uno R3) é transformado em porcentagem, que se estiver acima de 40% ativa um servo que gira em 90°, que em uso prático faria com que um motor girasse escondendo um varal por exemplo, mas alterando o código poderiamos utilizar o sensor de chuva para qualquer outra finalidade.

```cpp
#include <Wire.h> 
#include <LiquidCrystal_I2C.h>
#include <Servo.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

Servo servo;

// Definição dos pinos
int pinServo = 6;
int pinSensor = A0;
int umido = 11;
int seco = 9;
int func = 13;

// Variável global para armazenar a porcentagem
int porcento = 0;

void setup() {
  lcd.init();
  lcd.backlight();
  
  pinMode(umido, OUTPUT);
  pinMode(func, OUTPUT);
  pinMode(seco, OUTPUT);
  servo.attach(pinServo);
  
  lcd.setCursor(0, 0);
  lcd.print("Espere, Iniciali");
  lcd.setCursor(0, 1);
  lcd.print("zando O Sistema.");
  delay(1000);
  lcd.clear();
  lcd.setCursor(5,0);
  digitalWrite(func, HIGH);
  lcd.print("Pronto!");
  delay(500);
  lcd.clear();
  
  // Inicia o monitor serial para você ver os valores (opcional, mas recomendado)
  Serial.begin(9600); 
}

void loop() {
  // 1. Lê o valor bruto do sensor (0 a 1023)
  int leituraSensor = analogRead(pinSensor);            
  
  // 2. Converte para porcentagem (0 a 100)
  // Note que aqui não usamos "int" antes de porcento, pois ela já foi criada lá em cima
  porcento = map(leituraSensor, 0, 1023, 0, 100); 
  
  // Imprime o valor no monitor serial para ajudar a testar
  Serial.print("Umidade Em: ");
  Serial.print(porcento);
  Serial.println("%");
   
  // 3. Lógica do Servo
  if (porcento > 40) {
    servo.write(90); // Move para 90 graus
    Serial.println("Varal Recolhido");
    digitalWrite(umido, HIGH);
    digitalWrite(seco, LOW);
    lcd.clear();
    lcd.setCursor(0,0);   
    lcd.print("Umidade Alta:");
    lcd.setCursor(0,1);   
    lcd.print(porcento);
    lcd.print("%");
    delay(1000);
  } else {
    servo.write(0);  // Move para 0 graus
    Serial.println("Sem Chuva");
    digitalWrite(seco, HIGH);
    digitalWrite(umido, LOW);
    lcd.clear();
    lcd.setCursor(0,0);   
    lcd.print("Umidade Baixa:");
    lcd.setCursor(0,1);   
    lcd.print(porcento);
    lcd.print("%");
    delay(1000);
  }
  
  delay(15); // Pequena pausa para estabilidade


delay(750);

}
```

![Imagem do sensor de chuva com servo](Imagem-do-sensor-de-chuva-com-servo.png)
