> ## Importei a biblioteca bluetooth 

`#include "BluetoothSerial.h"`

Em seguida inicializei o serial bluetooth

`BluetoothSerial SerialBT;`

### Definição de pinos e void setup()

Os pinos que vamos usar são:

`// right
int fd1 = 26;
int fd2 = 27;
int dpwm = 13;

// left
int fe1 = 25;
int fe2 = 19;
int epwm = 21`

No void loop() definimos a atualização do serial, o nome do dispositivo bluetooth, nossos pinos e criamos 2 canais para controlar a tensão das portas da ponte H

`Serial.begin(115200);
  SerialBT.begin("Esp32 car");//nome do dispositivo

  // define os pinos
  pinMode(fe1, OUTPUT);
  pinMode(fe2, OUTPUT);
  pinMode(epwm, OUTPUT);

  pinMode(fd1, OUTPUT);
  pinMode(fd2, OUTPUT);
  pinMode(dpwm, OUTPUT);

  > 1. // configuração para controlar a ponte H
> 1.   ledcSetup(0, 5000, 12);//canal para esquerdo
> 1.   ledcSetup(1, 5000, 12);//canal para o direito
> 1.   ledcAttachPin(epwm, 0);
> 1.   ledcAttachPin(dpwm, 1);
> 1.   // inicia como 0
> 1.   ledcWrite(0, 0);
  ledcWrite(1, 0);`

