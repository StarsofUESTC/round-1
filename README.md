### 项目：点灯&联网
#### 1、点灯
##### 1.1、使用ESP32开发板和ArduinoIDE开发环境，执行点灯命令
```C
void setup() {
  // put your setup code here, to run once:
  //设定引脚为输出模式
  pinMode(led_pin,OUTPUT);
  //点亮LED,给引脚赋一个高电平的值
  digitalWrite(led_pin,HIGH);

}

void loop() {
  // put your main code here, to run repeatedly:

}

```
##### 1.2、效果图
![lit the light](75ff9cfa294e2ac8a44ac08ad4d20ad2_720.png)

#### 2、联网
##### 2.1、连接并找出手机热点的IP地址
```C
#include <WiFi.h>
void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);

  Serial.print("正在连接到: ");
  Serial.println("Stars_iPhone");
  Serial.println("【测试】串口通信正常！程序已开始执行！");
  WiFi.begin("Stars_iPhone","ivfusbivm");

  int attempts = 0;

  while(WiFi.status() != WL_CONNECTED && attempts < 30){
    delay(500);
    Serial.print(".");
    attempts++;
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n✅ 连接成功！IP地址: " + WiFi.localIP().toString());
  } else {
    Serial.println("\n❌ 连接失败！请检查热点信息。");
  }

}

void loop() {
  // put your main code here, to run repeatedly:

}

```
##### 2.2、搭建网页服务器，并与点灯操作关联
```C
#include <WiFi.h>       // ESP32专用的WiFi库
#include <WebServer.h>  // ESP32专用的WebServer库

// 替换为你的Wi-Fi信息
const char* ssid = "Stars_iPhone";
const char* password = "ivfusbivm";

// 定义LED引脚
#define LED_PIN 5

// 在端口80上创建一个服务器对象
WebServer server(80);

// 处理根路径“/”的函数
void handleRoot() {
  // 构建一个简单的HTML网页，包含两个按钮
  String html = "<!DOCTYPE html> <html> <head> <meta charset='UTF-8'> 
<title>ESP32遥控器</title> <style>body{font-family:Arial; text-align:center; 
margin-top:50px;} button{padding:10px 20px; font-size:16px; margin:10px;}</
style> </head> <body>";
  html += "<h1>ESP32 LED遥控器</h1>";
  html += "<p><a href='/on'><button style='background-color: #4CAF50; color: 
white;'>开灯</button></a></p>";
  html += "<p><a href='/off'><button style='background-color: #f44336; color: 
white;'>关灯</button></a></p>";
  html += "</body> </html>";
  server.send(200, "text/html", html);
}

// 处理“/on”路径的函数
void handleOn() {
  digitalWrite(LED_PIN, HIGH); // 点亮LED
  Serial.println("收到开灯指令");
  // 返回一个提示信息，并自动跳转回首页
  server.send(200, "text/html", "<html><head><meta http-equiv='refresh' 
content='2;url=/'></head><body><p>LED已打开,2秒后返回...</p></body></html>");
}

// 处理“/off”路径的函数
void handleOff() {
  digitalWrite(LED_PIN, LOW); // 熄灭LED
  Serial.println("收到关灯指令");
  server.send(200, "text/html", "<html><head><meta http-equiv='refresh' 
content='2;url=/'></head><body><p>LED已关闭,2秒后返回...</p></body></html>");
}

// 处理未找到的路径（404错误）
void handleNotFound() {
  server.send(404, "text/plain", "404: Not found");
}

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW); // 初始化时确保LED熄灭

  // 连接Wi-Fi
  WiFi.begin(ssid, password);
  Serial.print("正在连接WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi连接成功!");

  // 打印IP地址到串口监视器
  Serial.print("ESP32的IP地址是: ");
  Serial.println(WiFi.localIP());

  // 设置服务器路由（将URL路径绑定到处理函数）
  server.on("/", handleRoot);   // 当访问根目录时
  server.on("/on", handleOn);   // 当访问 “/on” 时
  server.on("/off", handleOff); // 当访问 “/off” 时
  server.onNotFound(handleNotFound); // 当访问不存在的路径时

  // 启动服务器
  server.begin();
  Serial.println("Web服务器已启动!");
  Serial.println("请用浏览器访问以上IP地址");
}

void loop() {
  server.handleClient(); // 持续监听客户端的请求
}
```
##### 2.3、效果图
<video control the light="1075cc7a57a800b1747c4f49002a0b71.mp4" title="Title"></
video>
