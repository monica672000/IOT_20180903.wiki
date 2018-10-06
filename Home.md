//磁簧接線
//磁簧1= ESP8266.D3
//磁簧2= ESP8266.接地

#define D3 0

void setup() {
  pinMode(D3,INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {
bool D3Value = digitalRead(D3);
Serial.print("D3Value:");
Serial.println(D3Value);
delay(100);
}

