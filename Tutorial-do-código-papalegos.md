## Immportar biblioteca bluetooth 

`#include "BluetoothSerial.h"`

`#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
`#error Bluetooth is not enabled! Please run ``make menuconfig`` to and enable it 
#endif `

Em seguida inicialize o serial bluetooth 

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

  // configuração para controlar a ponte H
  ledcSetup(0, 5000, 12);//canal para esquerdo
  ledcSetup(1, 5000, 12);//canal para o direito
  ledcAttachPin(epwm, 0);
  ledcAttachPin(dpwm, 1);
  // inicia como 0
  ledcWrite(0, 0);
  ledcWrite(1, 0);`

